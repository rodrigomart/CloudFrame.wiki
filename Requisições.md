**HttpRequest** fornece vários métodos para que você obtenha dados da requisição HTTP.

* [ProtocolVersion](#protocolversion)
* [AuthToken](#authtoken)
* [ContentCharset](#contentcharset)
* [ContentType](#contenttype)
* [Method](#method)
* [Scheme](#scheme)
* [Host](#host)
* [Uri](#uri)
* [Address](#address)
* [Port](#port)
* [Obtendo dados de GET e POST](#obtendo-dados-de-get-e-post)
* [Request content](#request-content)
* [Verificações](#verificações)

## ProtocolVersion
Retorna a versão do protocolo HTTP.

``` php
string HttpRequest::ProtocolVersion()
```

## AuthToken
Token de autenticação.

``` php
string HttpRequest::AuthToken()
```

## ContentCharset
Codifica o conteúdo da requisição.

``` php
string HttpRequest::ContentCharset()
```

## ContentType
Tipo de conteúdo da requisição.

``` php
string HttpRequest::ContentType()
```


## Method
Método da requisição HTTP.

``` php
string HttpRequest::Method()
```

## Scheme
Protocolo de comunicação.

``` http
string HttpRequest::Scheme()
```

## Host
Endereço do servidor.

``` php
string HttpRequest::Host()
```

## Uri
URI de caminho dos dados em formato array.

``` php
array HttpRequest::Uri()
```

## Address
Endereço do cliente.

``` php
string HttpRequest::Address()
```

## Port
Porta do cliente.

``` php
int HttpRequest::Port()
```

## Obtendo dados de GET e POST
O **HttpRequest** oferece dois métodos para obter os dados que foram passados por _GET_ e _POST_.

Para facilitar, em alguns casos os métodos *GET* e o *POST* aceitam que índices sejam passados para o nome do campo separado por *:*

#### GET
``` php
mixed HttpRequest::Get(string field)
```

#### POST
``` php
mixed HttpRequest::Post(string field)
```

## Content
Por este método é possível obter o conteúdo do corpo da requisição.

``` php
string HttpRequest::Content()
```

## Verificações
Alguns métodos de verificação são oferecidos dependendo do tipo do método da requisição:

#### Verifica se é GET
``` php
bool HttpRequest::IsGet()
```

#### Verifica se é PUT
``` php
bool HttpRequest::IsPut()
```

#### Verifica se é PATCH
``` php
bool HttpRequest::IsPatch()
```

#### Verifica se é DELETE
``` php
bool HttpRequest::IsDelete()
```

#### Verifica se é POST
``` php
bool HttpRequest::IsPost()
```

#### Verifica se é XREQUEST
``` php
bool HttpRequest::IsXhr()
```