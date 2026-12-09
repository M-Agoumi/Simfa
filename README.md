# Simfa

A PHP MVC framework I wrote to understand frameworks.

Router, dependency injection, an ORM with migrations, a template engine, forms, middleware and a console, written from scratch in PHP 8 for a school project that banned every framework I hadn't written myself.

## Features

- Reflection-based dependency injection and route model binding
- ORM with validation, query builder and migrations
- Compiled, cached templates with layouts and CSRF

## Contents

- [Why I wrote it](#why-i-wrote-it)
- [Routing](#routing)
- [Controllers and dependency injection](#controllers-and-dependency-injection)
- [Models, validation and the ORM](#models-validation-and-the-orm)
- [Migrations](#migrations)
- [The Gaster template engine](#the-gaster-template-engine)
- [Middleware and security](#middleware-and-security)
- [The console](#the-console)
- [What it taught me](#what-it-taught-me)

## Why I wrote it

At 42 (1337) the Camagru project asks for an Instagram-like site in PHP, with one rule: no framework, micro-framework or library you didn't write yourself. Plain PHP with an MVC layout gets messy fast, so I wrote the framework first and built Camagru on top of it.

The real goal was to understand. I wrote Simfa to learn object-oriented programming properly and to see how frameworks like Symfony and Laravel work on the inside: how a request finds its controller, how a container builds objects, how an ORM turns a class into SQL and how a template engine compiles. Every piece below is something I first used in a real framework and then rebuilt from scratch to understand it.

- About 5,900 lines of PHP 8.1, no Composer packages underneath
- Its own autoloader, router, DI, ORM, migrations, templates, forms, CLI
- Camagru (the Instagram clone) runs on it

## Routing

Routes live in `routes/web.php` (and `routes/api.php` for the API interface). A route maps a path to a closure, a view name or a `[Controller, method]` pair. Routes can be named, so links don't hard-code URLs, and a `magic` route turns the last path segment into a variable: the name in `{braces}` is the model property to look the record up by, and `route()` fills it back in.

`routes/web.php`

```php
use Simfa\Framework\Router;
use Controller\PostController;

Router::get('/', [PostController::class, 'index'])->name('home');

// GET and POST on the same path (show the form, then handle it)
Router::request('/post/new', [PostController::class, 'create'])->name('post.new');

// "magic" route: /post/my-first-post -> show() receives the Post whose slug matches
Router::magic('/post/{slug}', [PostController::class, 'show'])->name('post.show');

// keep old links alive
Router::redirect('/feed', '/');
```

`views/templates/post/index.gaster.php`

```php
<a href="<?= route('post.new') ?>">Write a post</a>
<a href="<?= route('post.show', $post->getSlug()) ?>"><?= $post->getTitle() ?></a>
```

## Controllers and dependency injection

Controllers extend `Simfa\Action\Controller`. Before calling an action, the router reads its signature with reflection and builds every argument: the current `Request`, `Session` or other app services by name, any class by type, and for a model bound to a magic route it runs the lookup itself. A slug that matches nothing becomes a 404 before your code runs. Every action also passes through the built-in IP firewall middleware first.

`src/Controller/PostController.php`

```php
namespace Controller;

use Middleware\AuthMiddleware;
use Model\Post;
use Simfa\Action\Controller;
use Simfa\Framework\Request;

class PostController extends Controller
{
    public function __construct()
    {
        // only the listed actions go through this middleware
        $this->registerMiddleware(new AuthMiddleware(['create']));
    }

    public function show(Post $post): string
    {
        return $this->render('post.show', [
            'post'  => $post,
            'title' => $post->getTitle(),
            'draft' => $post->getStatus() == 0,
        ]);
    }

    public function create(Post $post, Request $request): string
    {
        if ($request->isPost()) {
            $post->loadData($request->getBody());
            if ($post->validate() && $post->save())
                redirect('/post/' . $post->getSlug());
        }

        return $this->render('post.create', ['model' => $post]);
    }
}
```

## Models, validation and the ORM

A model extends `DbModel`: its properties are the columns, `rules()` declares validation, and the base class gives `save()`, `update()`, `delete()`, `findOne()`, `findAllBy()`, `getCount()`, pagination and generated getters and setters (`getTitle()`, `setTitle()`).

`src/Model/Post.php`

```php
namespace Model;

use Simfa\Framework\Db\DbModel;

class Post extends DbModel
{
    protected ?int $entityID = null;
    protected ?string $title = null;
    protected ?string $slug = null;
    protected ?string $body = null;
    protected ?int $status = 0;

    protected static string $tableName = 'posts';

    public function rules(): array
    {
        return [
            'title' => [self::RULE_REQUIRED, [self::RULE_MAX, 'max' => 120]],
            'slug'  => [self::RULE_REQUIRED, [self::RULE_UNIQUE, 'class' => self::class]],
            'body'  => [self::RULE_REQUIRED, [self::RULE_MIN, 'min' => 20]],
        ];
    }
}
```

```php
$post = Post::findOne(['slug' => 'hello-world']);
$count = (new Post())->getCount(['status' => 1]);

// or build the query yourself
$latest = (new Post())->queryBuilder()
    ->select(['title', 'slug'])
    ->where('status', '=', '1')
    ->and()->where('created_at', '>', '2021-01-01')
    ->order('created_at')->desc()
    ->limit(10)
    ->get();
```

Validation messages are translated (`translation/en.lang.php`, `fr.lang.php`) and include rules like one uppercase letter, digits only or not all digits, which Camagru's sign-up form uses.

## Migrations

Schema changes are versioned PHP classes with `up()` and `down()`, written with a small schema builder (columns, defaults, nullable, unique, foreign keys with `onDelete`). This is the real first migration from the repo:

`migrations/mg0001_creating_user_table.php`

```php
class mg0001_creating_user_table
{
    public function up()
    {
        Migration::create('user', function (Schema $table) {
            $table->id();
            $table->string('name')->nullable();
            $table->string('username')->nullable();
            $table->string('password')->nullable();
            $table->smallInt('status')->default(0);
            $table->string('picture')->nullable();
            $table->string('ip_address')->nullable();
            $table->timestamps();

            return $table;
        });
    }

    public function down()
    {
        Migration::drop('user');
    }
}
```

## The Gaster template engine

Views are `.gaster.php` files compiled to plain PHP and cached in `var/cache/gaster`, recompiled when the source changes. `{{ var }}` is escaped with `htmlspecialchars`. There are layouts (`@layout`, with `@yield` in the layout file and `@section` in the view), `@include`, `@if` / `@elseif` / `@else`, `{{-- comments --}}` and a `@csrf` tag. Layouts live in `views/layout/<name>.layout.php`.

`views/templates/post/show.gaster.php`

```php
@layout('main')

@section('content')
    {{-- escaped with htmlspecialchars --}}
    <h1>{{ title }}</h1>

    @if($draft)
        <p class="draft">Draft</p>
    @else
        <p>Published</p>
    @endif
@endsection
```

Forms are generated from the model, so fields come back filled in and show their validation errors, and the CSRF token is added for you:

`views/templates/post/create.gaster.php`

```php
<?php $form = Form::begin($model, '/post/new') ?>
    <?= $form->field('title') ?>
    <?= $form->text('body') ?>
    <?= $form->submit('Publish') ?>
<?php Form::end() ?>
```

## Middleware and security

A middleware is a class with an `execute()` method that runs before the action. The framework ships a firewall that blocks banned IP addresses; your own can check anything, for example a logged-in user:

`src/Middleware/AuthMiddleware.php`

```php
namespace Middleware;

use Simfa\Framework\Application;
use Simfa\Framework\Exception\ForbiddenException;
use Simfa\Framework\Middleware\BaseMiddleware;

class AuthMiddleware extends BaseMiddleware
{
    // $this->action holds the actions passed to the constructor; empty means all of them
    public function execute()
    {
        $action = Application::$APP->controller->action;

        if (Application::isGuest() && (empty($this->action) || in_array($action, $this->action)))
            throw new ForbiddenException();
    }
}
```

- Sessions with flash messages. Every generated form carries a CSRF token, and with `CSRF_VERIFICATION` on, a request without a valid one is rejected
- Remember-me login tokens with an expiry, kept in HttpOnly cookies
- Maintenance mode that still lets localhost and chosen IP addresses in
- Errors mapped to clean 403, 404 and 500 pages, full traces in dev

## The console

`bin/console` handles the boring parts. Any class you put in `src/Command` is picked up as a new command.

```bash
php bin/console make:controller Post     # controller, a view and a route
php bin/console make:entity Post         # model class
php bin/console migrate:create           # new migration file
php bin/console migrate:migrate          # run pending migrations
php bin/console migrate:down 1           # roll back the last migration
php bin/console cache:clear              # drop compiled templates
php bin/console server:start             # local dev server (also stop, status, log)
php bin/console down 10.0.0.5            # maintenance mode (localhost and this IP still get in)
php bin/console up
```

## What it taught me

- Why frameworks lean on reflection and conventions, and what that costs
- How a container resolves constructor arguments recursively
- Where an ORM's abstractions leak, and why query builders exist
- Compiling templates once and caching them instead of parsing on every request
- That a framework is mostly error handling and good defaults

Today I use Symfony and Laravel at work. Having built the same pieces badly first is why I can read their source when something goes wrong.

## Requirements

- PHP 8.1
- OOP
- Reflection
- PDO
- MVC

## License

See [LICENSE](LICENSE).
