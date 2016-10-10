Aqui você ira encontrar o basico que precisa saber para construir sua aplicação alem de alguns exemplos de facil entendimento.

# Configuring Apache

Cloud frame depends on the Apache rewrite module that will redirect all requests to index.php. Here is the .htaccess file.

``` xml
# CACHE CONTROL
<IfModule mod_headers.c>
    Header set Connection keep-alive

    Header set Cache-Control "max-age=0, private"
</IfModule>

# REWRITE RULES
<IfModule mod_rewrite.c>
    RewriteEngine On

    RewriteRule ^(.*)$ index.php [L]
</IfModule>
```

# Criando o aplicativo

O CloudFrame e acompanhado de autoloader simples. Tudo que precisas ser feito e incluilo no index.php para que ele possa carregar todas as classes e funcionalidades necessarias.

``` php
# Autoloader
require 'autoload';
```

Now we can use use to bring the **Cloud**, **HttpRequest** and **HttpResponse** in our script so that it is not necessary to define its namespace every time it is used.

``` php
# Using CLOUD
use Cloud\Cloud;
use Cloud\Http\HttpRequest;
use Cloud\Http\HttpResponse;
```

Finally we will create the application, the **Cloud** class and our gateway to the application through which we will have access to methods for routing and execution.

``` php
# CloudFrame
$cloud = new Cloud();
```

The routes are fefinidas through the **Route** method that receives the path of the route and the procedure to be performed for this route. For more information see the documentation routes.

``` php
# Main route
$cloud->Route('home', function(){
    # Http requests
    $address = HttpRequest::Address();
    $port    = HttpRequest::Port();

    # Http response
    HttpResponse::Header('Content-Type', 'text/plain; charset=UTF-8');
    HttpResponse::Content(sprintf(
        '<h1>Welcome to CloudFrame</h1>Your adress: %s:%s',
        $address,
        $port
    ));
});
```

All that remains now and Execultar our application through the **Run** method.

``` php
# Run application
$cloud->Run();
```