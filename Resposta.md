**HttpResponse** fornece vários métodos para você enviar a saída de dados para o usuário.

* [Status](#status)
* [Redirect](#redirect)
* [Header](#header)
* [Json](#json)
* [Status code](#status-code)
* [Reason phrase](#reason-phrase)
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

## Status Code
Returns the current state code of **HttpResponse**.

``` php
int HttpResponse::StatusCode()
```

## Reason Phrase
The **ReasonPhrase** returns this sentence in the state code.

``` php
string HttpResponse::ReasonPhrase()
```

## Headers
The **Headers** method offers a cabeçarios list set for the **HttpResponse**.

``` http
array HttpResponse::Headers()
```

## Content
Through this method, you can set and get the content request body.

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