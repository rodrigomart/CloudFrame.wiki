* [Estrutura](#Estrutura)
* [config/autoload.php](#config/autoload.php)
** [Helpers](#Helpers)
* [config/database.php](#config/database.php)
* [controllers](#controllers)
* [views](#views)
* [helpers](#helpers)
* [libraries](#libraries)
* [routes.php](#routes.php)

# Estrutura

A estrutura de diretórios do CloudFrame 2 é simples:

``` php
/app/
-- config/
   -- autoload.php
   -- database.php
-- models/
-- comtrollers/
-- views/
-- helpers/
-- libraries/
-- routes.php
```

# config/autoload.php

## Helpers

Helpers são conjuntos de funções que auxiliam na execução de tarefas. Quando um helper é carregado em _config/autoload.php_ suas funções podem ser chamadas de qualquer lugar.

Exemplo: _helpers/foo.php_
```php
if (!function_exists('bar'))
{
	function bar($hello)
	{
		echo $hello;
	}
}
```
 
Carregando o Helper **foo.php**:
```php
$autoload['helper'] = array("foo");
```
# config/database.php

Aqui você pode informar os dados de conexão com o banco de dados _MySQL_.

# controllers

Controllers são as classes cujos métodos serão acessados através de rotas estabelecidas no arquivo _routes.php_

# views

As Views devem conter um código HTML para mostrar algo melhor formatado para o usuário.

# helpers

Aqui devem ser colocados os helpers utilizados na aplicação. Para que funcionem, é necessário que sejam carregados utilizando o aquivo _config/autoload.php_

# libraries

Aqui você pode organizar as bibliotecas que deseja adicionar à sua aplicação.
_bibliotecas são carregadas utilizando o padrão PSR-4._

# routes.php

O _routes.php_ é responsável por registrar as rotas de acesso aos métodos dentro de controllers.

Exemplo: _routes.php_
```php
$cloud->Route('welcome/helloworld', 'Welcome@helloworld');
```
No exemplo acima, o usuário acessa o método **helloworld()** dentro da classe/controller **Welcome** através da uri _welcome/helloworld_.