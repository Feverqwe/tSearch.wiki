## About
exKit - Tools that allow easy create new trackers. To enable this feature, you need to add "@require exKit" in meta.

## Search 
Type | Properties | Description
--- | --- | ---
string | (Optional) <br> loginUrl | Login url
string | (Optional) <br> loginFormSelector | Login form selector, if found will show login icon
string | searchUrl | Seacrh url, where %search% replaced to query
Selector | (Optional) <br> nextPageSelector | Selector must match link to next page
string | (Optional) <br> baseUrl | Url for relative links
string | requestType | Request method GET or POST
string | (Optional) <br> requestData | Querystring, where %search% replaced to query
string | (Optional) <br> requestMimeType | Request mime type
string | listItemSelector | Selector for rows in table
Array | listItemSplice | Skit rows from top and bottom [{number} top, {number} bottom]
function | onBeforeRequest | Call before request <br> function onBeforeRequest({tracker: Tracker, query: string} details)
function | onAfterRequest | Call after request <br> function onAfterRequest({tracker: Tracker, query: string, data: string, responseUrl: string, requestUrl: string} details)
function | onBeforeDomParse | Call before dom parse <br> function onBeforeDomParse ({tracker: Tracker, query: string, data: string, responseUrl: string, requestUrl: string} details)
function | onAfterDomParse | Call after dom parse <br> function onAfterDomParse({tracker: Tracker, query: string, data: string, responseUrl: string, requestUrl: string, $dom: $(DocumentFragment)} details)
TorrentSelector | torrentSelector | Object with torrent rows
function | onGetListItem | Call when match torrentSelector <br> function onGetListItem({tracker: Tracker, query: string, data: string, responseUrl: string, requestUrl: string, $dom: $(DocumentFragment), $node: $(Node)} details)
TorrentSelectorHandlers | onGetValue | Call when some TorrentSelector is matched
TorrentSelectorHandlers | onSelectorIsNotFound | Call when some TorrentSelector is not found
TorrentSelectorHandlers | onEmptySelectorValue | Call when TorrentSelector value is empty

## Code
Type | Properties | Description
--- | --- | ---
Search | search | Search object

## API_exKit
API_exKit(Code details)

Type | Properties | Description
--- | --- | ---
Code | details | Tracker code