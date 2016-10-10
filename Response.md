**HttpResponse** provides several methods for you to deliver the output to the User. The use of a static class was defined considering each unique and unalterable request.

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
Sets the status code and the phrase status.

``` php
HttpResponse::Status(int code, string $reasonPhrase='')
```

## Redirect
Create a redirect cabeçario with a specific code.

``` php
HttpResponse::Redirect(string $url, int $status=null)
```

## Header
Set http headers.

````php
HttpResponse::Header(string $name, string $value)
````

## Json
Through the **Json** method it is possible to define the output _data_ of a json beyond the _status_ code and the _encoding_ used.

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