* [config](#config)
	* [autoload](#autoload)
	* [database](#database)
* [controllers](#controllers)
* [models](#models)
* [views](#views)
* [helpers](#helpers)
* [libraries](#libraries)
* [routes](#routes)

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

# config

## autoload
_/app/config/autoload.php_

### > helpers
_/app/config/autoload.php > helper[]_

Helpers são conjuntos de funções que auxiliam na execução de tarefas. Quando um helper é carregado em _/app/config/autoload.php_ suas funções podem ser chamadas de qualquer lugar.

Carregando o helper **foo.php**:
```php
$autoload['helper'] = array("foo");
```

Exemplo: _/app/helpers/foo.php_
```php
if (!function_exists('bar'))
{
	function bar($hello)
	{
		echo $hello;
	}
}
```
 
## database
_/app/config/database.php_

Aqui você pode informar os dados de conexão com o banco de dados _MySQL_.

Exemplo:
```php
$db['host'] = 'localhost';
$db['port'] = 3306;
$db['user'] = 'root';
$db['pass'] = '';
$db['bank'] = 'mydb';
```

Também é possivel registrar queries que serão executadas na inicialização.

Exemplo:
```php
$db['queries'] = [
	"SET @@SESSION.TIME_ZONE = '+00:00';"
];
```

# controllers
_/app/controllers/_

Controllers são as classes cujos métodos serão acessados através de rotas estabelecidas no arquivo _routes.php_

Exemplo _/app/controllers/Welcome.php_:
```php
namespace App\Controllers;

use Cloud\Controller;
use Cloud\Libraries\Http\HttpRequest;
use Cloud\Libraries\Http\HttpResponse;

class Welcome extends Controller
{
	public function helloworld()
	{
		HttpResponse::Header('Content-Type', 'text/html; charset=UTF-8');
		
		$data['Hello'] = 'Olá';
		$data['World'] = 'Mundo!';
		$data['msg'] = 'Bem-vindo ao '.$this->getCFName().'!';
		$data['Version'] = $this->getCFVersion();
		$data['Path'] = BASE_PATH;
		echo view('welcome/helloworld.html', $data);
	}
}
```

# models
_/app/models/_

Models são classes utilizadas em controllers que executam tarefas trabalhando com dados.

# views
_/app/views/_

As Views devem conter um código HTML para mostrar algo melhor formatado para o usuário.

# helpers
_/app/helpers/_

Aqui devem ser colocados os helpers utilizados na aplicação. Para que funcionem, é necessário que sejam carregados utilizando o aquivo _/app/config/autoload.php_

# libraries
_/app/libraries/_

Aqui você pode organizar as bibliotecas que deseja adicionar à sua aplicação.
_bibliotecas são carregadas utilizando o padrão PSR-4._

# routes
_/app/routes.php_

O _routes.php_ é responsável por registrar as rotas de acesso aos métodos dentro de controllers.

Exemplo: _routes.php_
```php
$cloud->Route('welcome/helloworld', 'Welcome@helloworld');
```
No exemplo acima, o usuário acessa o método **helloworld()** dentro da classe/controller **Welcome** através da uri _welcome/helloworld_.