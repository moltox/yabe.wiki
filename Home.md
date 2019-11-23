Welcome to the yabe wiki!

Requirements:

laravel authentication

adding CustomField trait to User Model


php artisan vendor:publish --tag=yabe-config
php artisan vendor:publish --tag=yabe-breadcrumbs-config
php artisan vendor:publish --tag=customfield-config

This package comes with RoleMiddleware, PermissionMiddleware and RoleOrPermissionMiddleware middleware. You can add them inside your app/Http/Kernel.php file.

protected $routeMiddleware = [
    // ...
    'role' => \Spatie\Permission\Middlewares\RoleMiddleware::class,
    'permission' => \Spatie\Permission\Middlewares\PermissionMiddleware::class,
    'role_or_permission' => \Spatie\Permission\Middlewares\RoleOrPermissionMiddleware::class,
];