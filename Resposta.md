**HttpResponse** fornece vários métodos para você enviar a saída de dados para o usuário.

* [Status](#status)
* [Redirect](#redirect)
* [Header](#header)
* [Json](#json)
* [StatusCode](#statuscode)
* [Reasonphrase](#reasonphrase)
* [Headers](#headers)
* [Content](#content)
* [Verifications](#verifications)

## Status
Define o código e a frase de status da resposta.

``` php
HttpResponse::Status(int code, string $reasonPhrase='')
```

## Redirect
Cria um cabeçalho de redirecionamento com o código especificado.

``` php
HttpResponse::Redirect(string $url, int $status=null)
```

## Header
Define os cabeçalhos HTTP.

````php
HttpResponse::Header(string $name, string $value)
````

## Json
Pelo método **Json** é possível definir a saída de dados em _JSON_ além do código de status e codificação utilizados.

``` php
HttpResponse::Json(array $data, int $status, int $encoding)
```

## StatusCode
Retorna o código de status atual do **HttpResponse**.

``` php
int HttpResponse::StatusCode()
```

## ReasonPhrase
Retorna a frase referente ao código de status atual.

``` php
string HttpResponse::ReasonPhrase()
```

## Headers
Retorna uma **array** com todos os cabeçalhos definidos para o **HttpResponse**.

``` http
array HttpResponse::Headers()
```

## Content
Por este método, é possível definir e obter o corpo da requisição.

``` php
string HttpResponse::Content(string $data)
```

## Verifications
Some verification methods are offered for the type of the response method.

#### IsOk
Check for any OK

``` php
bool HttpResponse::IsOk()
```

#### IsEmpty
Check for any EMPTY

``` php
bool HttpResponse::IsEmpty()
```

#### IsInformational
Check for any INFORMATIONAL

``` php
bool HttpResponse::IsInformational()
```

#### IsRedirect
Check for any REDIRECT

``` php
bool HttpResponse::IsRedirect()
```

#### IsForbidden
Check for any FORBIDDEN

``` php
bool HttpResponse::IsForbidden()
```

#### IsNotFound
Check for any NOT FOUND

``` php
bool HttpResponse::IsNotFound()
```