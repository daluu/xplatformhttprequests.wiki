# Foreword

This is a live working document, the API spec might change a bit here and there, but it should be mostly stable in the high level definition.

# Overview

The library contains an HTTP Request object class and an HTTP Response object class. The majority of functionality is focused on request object and the response object is mostly a data structure for dealing with the response.

Default values not globally defined for class members yet, they may be implementation dependent until finalized.

Initially, the spec focuses on synchronous HTTP requests, but may cover asynchronous requests later.

## Specifications version 0.9

## HttpRequest

The object class should have implicit cookie handling (i.e. persistence w/o user manually managing/persisting cookies between requests). Only cookies are preserved between requests unless cleared. Other data should be reset after each request.

### Members

* **headers** - a hash, map, dictionary, collection, or associative array containing the headers as key value pairs. Implementations may or may not come with predefined headers, default assumption is empty collection.
* **cookies** - a hash, map, dictionary, collection, or associative array containing the cookies as key value pairs
* **queryStringParams** - a hash, map, dictionary, collection, or associative array containing the GET query string parameters as key value pairs
* **postParams** - a hash, map, dictionary, collection, or associative array containing the POST parameters (usually for web form submission) as key value pairs
* **timeout** - (optional) defines the HTTP request timeout (integer)
* **encoding** - (optional) defines the encoding of the HTTP response (as string, and e.g. "utf8"). Can define as part of HTTP headers instead.
* **followRedirects** - (optional) boolean flag defining whether to follow HTTP redirects when making the request or not. Not all implementations may implement this. If not implemented, user will have to manually follow redirects.
* **maxRedirects** - (optional) defines how many redirects the request will allow before aborting. Not all implementations may implement this.
* **ContentType** - an enumerated type defining the content type used on POST/PUT requests. For languages that do not have enums, this would be an approximation to an "enum".
  * **FORM-DATA** - e.g. application/x-www-form-urlencoded
  * **MULTIPART-FORM-DATA** - e.g. multipart/form-data, file uploads w/ or w/o POST params
  * **TEXT** - e.g. text/html, text/plain
  * **JSON** - e.g. application/json
  * **XML** - e.g. application/xml

### Methods

### Member methods

* **setHeader(headerName,value)** - a (convenience) method to add a header or update its value. In some implementations, the headers collection object is available for direct access
* **setCookie(cookieName,value)** - a (convenience) method to add a cookie or update its value. In some implementations, the cookies collection object is available for direct access
* **deleteCookie(cookieName)** - a (convenience) method to delete a cookie. In some implementations, the cookies collection object is available for direct access
* **clearCookies()** - a (convenience) method to delete all cookies. In some implementations, the cookies collection object is available for direct access
* **setQueryStringParam(paramName,value)** - a (convenience) method to add a query string parameter or update its value. In some implementations, the queryStringParams collection object is available for direct access
* **setPostParam(paramName,value)** - a (convenience) method to add a POST parameter or update its value. In some implementations, the postParams collection object is available for direct access

### Request Methods

All methods below will return an HttpResponse object back.

* **get(url)**
* **downloadFile(url,[downloadFilePath])** - a GET request that returns a file path (as string or file handle) rather than text string or binary byte string/array. Download file path is optional parameter, and if not specified, will use system temp file location. In some implementations, the download file path might be required.
* **uploadFile(url,filePath)** - a POST request for uploading a file. File path is a string. May optionally support passing along POST parameters with the file upload.
* **post(url,HttpRequest.ContentType,data)**
* **put(url,HttpRequest.ContentType,data)** - optional, some implementations may not have this
* **delete(url)** - optional, some implementations may not have this
* **head(url)** - optional, some implementations may not have this
* **options(url)** - optional, some implementations may not have this

## Internal implementation details

Internally, the HttpRequest class should implicitly handle data conversion and passing along data to make the HTTP request. For example:

* Private/helper method(s) that convert the queryStringParams and postParams collection of key value pairs into appropriate final query string or POST form data to send for the request w/o the user having to reformat or construct as a single string. All requests should including passing query string parameters if exist, even POST requests. POST parameters, if exist, only passed for POST requests (for ContentType.FORM-DATA and ContentType.MULTIPART-FORM-DATA), (optionally) file upload, and optionally PUT requests.

* Private/helper method to persist cookies by extracting from HTTP response and adding to or updating cookie collection of HttpRequest object before returning HttpResponse.

* Request methods should set the appropriate content type and content length based on the supplied ContentType enum value and data given.

## HttpResponse

### Members

* **data** - contains the HTTP response body content. Typically as a string, though some implementations may offer variants
* **statusCode** - contains the HTTP response status code (integer)
* **headers** - a hash, map, dictionary, collection, or associative array containing the headers as key value pairs
* **cookies** - a hash, map, dictionary, collection, or associative array containing the cookies as key value pairs
* **encoding** - defines the encoding of the HTTP response (as string, and e.g. "utf8")

### Methods

* **getHeader(headerName)** - a (convenience) method to fetch the header value. In some implementations, the headers collection object is available for direct access
* **getCookie(cookieName)** - a (convenience) method to fetch the cookie value. In some implementations, the cookies collection object is available for direct access