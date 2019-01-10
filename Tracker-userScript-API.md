## Types
* Result
* Torrent
* Event
* Request
* Response

## Methods
* API_event(string name, function callback)

* API_request(object details)

* API_getDoc(string html, string pageUrl)

* API_normalizeUrl(string pageUrl, string url)

* API_getInfo()

# Types

## Result
Type | Properties | Description
--- | --- | ---
boolean | success | Seach result status
Array[Torrent] | results | Search results
Event | nextPageRequest | When user press button "Load more" will be called this event. API_event must listen it.

## Torrent
Type | Properties | Description
--- | --- | ---
string | (optional) <br> categoryTitle  | Category titls
string | (optional) <br> categoryUrl | Category url
string | title | Torrent title
string | url | Torrent url
number | (optional) <br> size | Size
string | (optional) <br> downloadUrl | Donwload url
number | (optional) <br> seeds | Seeds
number | (optional) <br> peers | Peers
number | (optional) <br> date | Date format unix timestamp


## Event
Type | Properties | Description
--- | --- | ---
string | event  | Event name
\* | *  | Any other fields

## Request 
Type | Properties | Description
--- | --- | ---
string | url | Url
string | (optional) <br> method | Method
string or Object | (optional) <br> query | Query string or object with params or request body
string or Object | (optional) <br> body | Query string or object with params or request body
Object | (optional) <br> headers | Headers, array or key value object
boolean | (optional) <br> json | JSON.parse response body
string | (optional) <br> charset | Charset
string | (optional) <br> originUrl | Origin url, for proxy option

## Response
Type | Properties | Description
--- | --- | ---
string | url | Response url
number | statusCode | Status code
string | statusText | Status text
Object | headers | Response headers {key: value}
string | body | Response body

# Methods

## API_event
API_event(string name, function callback)

Type | Properties | Description
--- | --- | ---
string | name | Event name
function | callback| The callback parameter should be a function that looks like this: <br> function(Event details) {...};

When user search something call event "search", with details {query: string}. Function must return Promise with Result object.

## API_request
API_request(object details)

Returns Promise with **Response**

Type | Properties | Description
--- | --- | ---
Request | details  | Request details

## API_getDoc
API_getDoc(string html, string pageUrl)

Parse HTML string

Returns Document

Type | Properties | Description
--- | --- | ---
string | html  | Html string
string | pageUrl | Will used as base url

## API_normalizeUrl
API_normalizeUrl(string pageUrl, string pageUrl)

Convert url to absolute url

Returns string

Type | Properties | Description
--- | --- | ---
string | pageUrl | Page url
string | pageUrl | Will used as base url

## API_getInfo
API_getInfo()

Object with some information, like locale

Returns Object

