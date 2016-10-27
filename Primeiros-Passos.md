Aqui você irá encontrar o basico que precisa saber para construir sua aplicação além de alguns exemplos de fácil entendimento.

# Configurando Apache
O CloudFrame depende do "rewrite module" do Apache que irá redirecionar todas as requisições para o arquivo index.php. Aqui está o arquivo .htaccess.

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
O CloudFrame é acompanhado de um autoloader simples. Tudo que precisa ser feito é incluí-lo no arquivo index.php para que ele possa carregar todas as classes e funcionalidades necessárias.

``` php
# Autoloader
require 'autoload';
```

Agora podemos utilizar as classes **Cloud**, **HttpRequest** e **HttpResponse**.

``` php
# Using CLOUD
use Cloud\Cloud;
use Cloud\Http\HttpRequest;
use Cloud\Http\HttpResponse;
```

Finalmente vamos criar a aplicação. A classe **Cloud** é nosso gateway para a aplicação por onde iremos acessar os métodos para rotas e execuções.

``` php
# CloudFrame
$cloud = new Cloud();
```

As rotas são definidas pelo método **Route** que recebe o caminho da rota e o procedimento executado para este caminho. Para mais informações, veja a [documentação de rotas](https://github.com/rodrigomart/CloudFrame/wiki/Routes).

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

Por fim é só executar a aplicação pelo método **Run**.

``` php
# Run application
$cloud->Run();
```