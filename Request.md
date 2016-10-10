**HttpRequest** provides several methods for you to obtain data from the HTTP request. The use of a static class was defined by considering each unique and unalterable request.

* [Protocol version](#Protocol-version)
* [Authent token](#Authent-token)
* [Content charset](#Content-charset)
* [Content type](#Content-type)
* [HTTP method](#HTTP-method)
* [Scheme](#Sheme)
* [Host](#Host)
* [Uri](#Uri)
* [Remote address](#Remote-address)
* [Remote port](#Remote-porte)
* [Fetch GET and POST data](#Fetch-GET-and-POST-data)
* [Request content](#Request-content)
* [Verifications](#Verification)

## Protocol version
Version of the http protocol.

``` php
string HttpRequest::ProtocolVersion()
```

## Authent token
Authentication token.

``` php
string HttpRequest::AuthToken()
```

## Content charset
Codification of the content of the request.

``` php
string HttpRequest::ContentCharset()
```

## Content type
Type the content of the request.

``` php
string HttpRequest::ContentType()
```


## HTTP method
HTTP request method.

``` php
string HttpRequest::Method()
```

## Scheme
Communication protocol.

``` http
string HttpRequest::Scheme()
```

## Host
Server address.

``` php
string HttpRequest::Host()
```

## Uri
URL path of the data in the array format.

``` php
array HttpRequest::Url()
```

## Remote address
Client address.

``` php
string HttpRequest::Address()
```

## Remote port
Client port.

``` php
int HttpRequest::Port()
```

## Fetch GET and POST data
The **HttpRequest** offers two methods to get the data that was passed by _GET_ and _POST_.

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