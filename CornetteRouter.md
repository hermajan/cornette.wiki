You can use CornetteRouter for saving routes and your custom URLs to the database.


## Installation
Include configuration in your `config.neon`:
```neon
includes:
	- %appDir%/../vendor/hermajan/cornette/src/Configs/router.neon
```

Add it to your `RouteFactory` like this:
```php
public function __construct(RouterService $routerService) {
	$this->routerService = $routerService;
}

public function createRouter(): RouteList {
	$router->add(new CornetteRouter($this->routerService));
}
```

Add it to your `BasePresenter`:
```php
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