**HttpRequest** fornece vários métodos para que você obtenha dados da requisição HTTP.

* [ProtocolVersion](#protocolversion)
* [AuthToken](#authtoken)
* [Content charset](#content-charset)
* [Content type](#content-type)
* [HTTP method](#http-method)
* [Scheme](#scheme)
* [Host](#host)
* [Uri](#uri)
* [Remote address](#remote-address)
* [Remote port](#remote-porte)
* [Fetch GET and POST data](#getch-get-and-post-data)
* [Request content](#request-content)
* [Verifications](#verification)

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
Método de requisição HTTP.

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

To facilitate in some cases the *Get* and *Post* methods accept that indices are passed along to the field name separated by *:*

#### GET
``` php
mixed HttpRequest::Get(string field)
```

#### POST
``` php
mixed HttpRequest::Post(string field)
```

## Request content
Through this method it is possible to obtain the request body content.

``` php
string HttpRequest::Content()
```

## Verifications
Some verification methods are offered for the type of the request method.

#### Check for any GET
``` php
bool HttpRequest::IsGet()
```

#### Check for any PUT
``` php
bool HttpRequest::IsPut()
```

#### Check for any PATCH
``` php
bool HttpRequest::IsPatch()
```

#### Check for any DELETE
``` php
bool HttpRequest::IsDelete()
```

#### Check for any POST
``` php
bool HttpRequest::IsPost()
```

#### Check for any XREQUEST
``` php
bool HttpRequest::IsXhr()
```