## Types
* Result
* Torrent
* Event
* Request
* Response

## Methods
* API_event(string name, function callback)

* API_request(object details)

* API_sanitizeHtml(string html)

* API_deSanitizeHtml(string html)

* API_getDom(string html)

* API_normalizeUrl(string pageUrl, string relativeUrl)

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
number | (optional) <br> seed | Seeds
number | (optional) <br> peer | Peers
number | (optional) <br> date | Date format unix timestamp


## Event
Type | Properties | Description
--- | --- | ---
string | event  | Event name
* | *  | Any other fields

## Request 
Type | Properties | Description
--- | --- | ---
string | url | Url
string | (optional) <br> method | Method
string or Object | (optional) <br> data | Query string or object with params or request body
Object | (optional) <br> headers | Headers, key value object
boolean | (optional) <br> json | JSON.parse response body
number | (optional) <br> timeout | Timeout
string | (optional) <br> mimeType | Mime type

## Response
Type | Properties | Description
--- | --- | ---
number | statusCode | Status code
string | statusText | Status text
string | url | Response url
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

## API_sanitizeHtml
API_sanitizeHtml(string html)

Sanitize links, scripts, events and other.

Returns string

Type | Properties | Description
--- | --- | ---
string | html  | Html string

## API_deSanitizeHtml
API_deSanitizeHtml(string html)

DeSanitize links, scripts, events and other.

Returns string

Type | Properties | Description
--- | --- | ---
string | html  | Html string

## API_getDom
API_getDom(string html)

Parse HTML string

Returns DocumentFragment

Type | Properties | Description
--- | --- | ---
string | html  | Html string

## API_normalizeUrl
API_normalizeUrl(string pageUrl, string relativeUrl)

Convert url to absolute url

Returns string

Type | Properties | Description
--- | --- | ---
string | pageUrl | Page url
string | relativeUrl | Relative url

