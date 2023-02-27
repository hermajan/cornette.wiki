You can use CornetteRouter for saving routes and your custom URLs to the database.


## Installation
Setup [contributte/translation](https://github.com/contributte/translation) and [nettrine/orm](https://github.com/nettrine/orm).

Include configuration in your `config.neon`:
```neon
includes:
	- %appDir%/../vendor/hermajan/cornette/src/Configs/config.neon
```

Add router to your `RouteFactory` like this:
```php
use Cornette\Routers\{CornetteRouter, RouterService};

public function __construct(RouterService $routerService) {
	$this->routerService = $routerService;
}

public function createRouter(): RouteList {
	$router->add(new CornetteRouter($this->routerService));
}
```

Add SlugControl to your `BasePresenter`:
```php
use Cornette\Components\SlugControl;

/** @var SlugControl @inject */
public $slugControl;

protected function createComponentSlugControl(): SlugControl {
	return $this->slugControl;
}
```

## Usage
In your templates you can register slugs for URL in block like this:
```latte
{block slug}my-custom-url{/block}
```

Then visit page for template in browser. After reload of that page, your registered slug will be used for page. Routes will be saved in `routes` and `route_addresses` database tables.