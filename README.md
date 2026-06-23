![](https://heatbadger.now.sh/github/readme/contributte/framex/)

<p align=center>
  <a href="https://github.com/contributte/framex/actions"><img src="https://badgen.net/github/checks/contributte/framex/master?cache=300"></a>
  <a href="https://coveralls.io/r/contributte/framex"><img src="https://badgen.net/coveralls/c/github/contributte/framex?cache=300"></a>
  <a href="https://packagist.org/packages/contributte/framex"><img src="https://badgen.net/packagist/dm/contributte/framex"></a>
  <a href="https://packagist.org/packages/contributte/framex"><img src="https://badgen.net/packagist/v/contributte/framex"></a>
</p>
<p align=center>
  <a href="https://packagist.org/packages/contributte/framex"><img src="https://badgen.net/packagist/php/contributte/framex"></a>
  <a href="https://github.com/contributte/framex"><img src="https://badgen.net/github/license/contributte/framex"></a>
  <a href="https://bit.ly/ctteg"><img src="https://badgen.net/badge/support/gitter/cyan"></a>
  <a href="https://bit.ly/cttfo"><img src="https://badgen.net/badge/support/forum/yellow"></a>
  <a href="https://contributte.org/partners.html"><img src="https://badgen.net/badge/sponsor/donations/F96854"></a>
</p>

<p align=center>
Website 🚀 <a href="https://contributte.org">contributte.org</a> | Contact 👨🏻‍💻 <a href="https://f3l1x.io">f3l1x.io</a> | Twitter 🐦 <a href="https://twitter.com/contributte">@contributte</a>
</p>

Framework X integration for Nette applications, with DI extension, routing configuration, and middleware support.

## Versions

| State       | Version | Branch   | Nette | PHP     |
|-------------|---------|----------|-------|---------|
| dev         | `^0.3`  | `master` | 3.2+  | `>=8.2` |
| stable      | `^0.2`  | `master` | 3.2+  | `>=8.2` |

## Installation

To install latest version of `contributte/framex` use [Composer](https://getcomposer.org).

```bash
composer require contributte/framex
```

Register Nette extension.

```neon
extensions:
	framex: Contributte\FrameX\DI\FrameXExtension
```

## Configuration

Minimal configuration could look like this:

```neon
framex:
	routing:
		- path: /v1/ping
		  method: GET
		  controller: App\PingController

services:
	- App\PingController
```

Full configuration could look like this:

```neon
framex:
	# List of middlewares (position matters)
	middlewares:
		tracy: Contributte\FrameX\Middleware\TracyMiddleware(%debugMode%)
		cors: Contributte\FrameX\Middleware\CorsMiddleware
		negotiation: Contributte\FrameX\Middleware\NegotiationMiddleware
		# negotiationv2: Contributte\FrameX\Middleware\NegotiationV2Middleware

	# List of routes
	routing:
		- path: /v1/ping
		  method: GET
		  controller: App\PingController

		- path: /v1/job
		  method: POST
		  controller: App\CreateJobController

services:
	- App\PingController
	- App\CreateJobController
```

See more about Framework X at [official documentation](https://framework-x.org/).

## Controller

Controller is class that handles incoming HTTP request and returns HTTP response. Request & response are part of PSR-7.
Controller must be registered as service to [Nette DIC](https://doc.nette.org/en/dependency-injection/nette-container).

```php
<?php declare(strict_types = 1);

namespace App;

use Psr\Http\Message\ResponseInterface;
use Psr\Http\Message\ServerRequestInterface;
use React\Http\Message\Response;

final class PingController
{

	public function __invoke(ServerRequestInterface $request): ResponseInterface
	{
		return Response::html('pong');
	}

}
```

## Entrypoint & Index

In your `index.php` or somewhere else get `Contributte\FrameX\Application::class` from [Nette DIC](https://doc.nette.org/en/dependency-injection/nette-container) and call **run** method.

```php
<?php

require __DIR__ . '/../vendor/autoload.php';

$container = Bootstrap::boot();
$app = $container->getByType(Contributte\FrameX\Application::class);
$app->run();
```

## Examples

There is example project [contributte/framex-skeleton](https://github.com/contributte/framex-skeleton).

## Development

See [how to contribute](https://contributte.org) to this package. This package is currently maintained by these authors.

<a href="https://github.com/f3l1x">
    <img width="80" height="80" src="https://avatars2.githubusercontent.com/u/538058?v=3&s=80">
</a>

-----

Consider to [support](https://contributte.org/partners) **contributte** development team.
Also thank you for using this package.
