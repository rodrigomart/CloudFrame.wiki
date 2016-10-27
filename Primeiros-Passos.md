Aqui você irá encontrar o basico que precisa saber para construir sua aplicação além de alguns exemplos de fácil entendimento.

# Configurando Apache

O CloudFrame depende do "rewrite module" do Apache que irá redirecionar todas as requisições para o index.php. Aqui está o arquivo .htaccess.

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

# Criando a aplicação

O CloudFrame é acompanhado de um autoloader simples. Tudo que precisa ser feito é incluí-lo no index.php para que ele possa carregar todas as classes e funcionalidades necessárias.

``` php
# Autoloader
require 'autoload';
```

Agora podemos utilizar as classes **Cloud**, **HttpRequest** e **HttpResponse** em nosso código para que não seja necessário definir estes namespaces toda vez que usarmos.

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