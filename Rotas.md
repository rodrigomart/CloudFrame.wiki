A criação de rotas com CloudFrame é feita pelo método **Route**. Uma rota pode receber diversos métodos através de requisições **HttpRequest**.


## Método Route
O método **Route** aceita dois parâmetros:

1. O parâmetro _route_ é uma **string** que define um caminho virtual para o procedimento.
2. O parâmetro _procedure_ é um **callback** criado para executar o processamento da requisição.

``` php
$cloud->Route('home', function(){
  // Seu código
});
```

## Definindo rotas
As rotas são definidas em formato **string** e aceitam dois tipos de marcadores _(:any)_ e _(:num)_.

* O marcador _(:any)_ é usado tanto para textos quanto para números.
* O marcador _(:num)_ é usado exclusivamente para número.

Os marcadores são passados para a função de **callback** como parâmetros na mesma ordem da url.

``` php
$cloud->Route('home/(:any)', function($foo){
  // Seu código
});
```

## Funções de callback
O CloudFrame pode trabalhar com quatro tipos de procedimentos:

* Nome da **função** em formato string;
* Uma **classe** e um **método** em formato string. (Aqui é declarada como estática mas o método não deve ser estático);
* Uma **array** contendo um **objeto** e o nome do **método**;
* Uma função de **callback**.

``` php
$cloud->Route('home', 'function');
$cloud->Route('home', 'Class::Method');
$cloud->Route('home', [new Class, 'Method']);
$cloud->Route('home', function(){});
```

> Note:
Os parâmetros passados para o **callback** devem estar na ordem dos **marcadores** na **url** e podem conter um valor padrão.

### Exemplos:

``` php
/** Func */
function Func(page=1){
    // Seu código
}

/** Foo */
class Foo {
    /** Method */
    public function Bar($page=1){
        // Seu código
    }
}


$cloud->Route('foo/bar/(:num)', 'func');
$cloud->Route('foo/bar/(:num)', 'Foo::Bar');
$cloud->Route('foo/bar/(:num)', [new Foo, 'Bar']);
$cloud->Route('foo/bar/(:num)', function($page=1){
    // Seu código
});
```

## Checando rotas
Você pode checar se uma rota existe pelo método **RouteExists**.

``` php
if($Cloud->RouteExists('home')){
    // Seu código
}
```