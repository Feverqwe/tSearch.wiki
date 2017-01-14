## About
exKit - Tools that allow easy create new trackers. To enable this feature, you need to add "@require exKit" in meta.

## SelectorHeader
Type | Properties | Description
--- | --- | ---
function | (optional) <br> selectorName | Call then match selector <br> function selectorName({tracker: Tracker, query: string, data: string, responseUrl: string, requestUrl: string, $dom: $(DocumentFragment), $node: $(Node), item: Selector, key: key} details, [value])

## TorrentSelectorHandlers 
Type | Properties | Description
--- | --- | ---
SelectorHeader | (optional) <br> title | Call then match title 
SelectorHeader | (optional) <br> url | Call then match url 
SelectorHeader | (optional) <br> categoryTitle | Call then match categoryTitle 
SelectorHeader | (optional) <br> categoryUrl | Call then match categoryUrl 
SelectorHeader | (optional) <br> size | Call then match size 
SelectorHeader | (optional) <br> downloadUrl | Call then match downloadUrl 
SelectorHeader | (optional) <br> seed | Call then match seed
SelectorHeader | (optional) <br> peer | Call then match peer
SelectorHeader | (optional) <br> date | Call then match date 

## TorrentSelector
Type | Properties | Description
--- | --- | ---
Selector | title | Torrent title selector
Selector | url | Torrent url selector
Selector | (optional) <br> categoryTitle | Category title selector
Selector | (optional) <br> categoryUrl | Category url selector
Selector | (optional) <br> size | Torrent size selector
Selector | (optional) <br> downloadUrl | Download url selector
Selector | (optional) <br> seed | Seed selector
Selector | (optional) <br> peer | Peer selector
Selector | (optional) <br> date | Date selector

## Selector
Type | Properties | Description
--- | --- | ---
string | selector | Selector <br> $(Node).find('selector')
string | (optional) <br> attr | Attribute <br> $(Node).find('selector').attr('attr')

## Search 
Type | Properties | Description
--- | --- | ---
string | (optional) <br> loginUrl | Login url
string | (optional) <br> loginFormSelector | Login form selector, if found will show login icon
string | searchUrl | Seacrh url, where %search% replaced to query
Selector | (optional) <br> nextPageSelector | Selector must match link to next page
string | (optional) <br> baseUrl | Url for relative links
string | (optional) requestType | Request method GET or POST
string | (optional) <br> requestData | Querystring, where %search% replaced to query
string | (optional) <br> requestMimeType | Request mime type
string | listItemSelector | Selector for rows in table
Array | (optional) <br> listItemSplice | Skit rows from top and bottom [{number} top, {number} bottom]
function | (optional) <br> onBeforeRequest | Call before request <br> function onBeforeRequest({tracker: Tracker, query: string} details)
function | (optional) <br> onAfterRequest | Call after request <br> function onAfterRequest({tracker: Tracker, query: string, data: string, responseUrl: string, requestUrl: string} details)
function | (optional) <br> onBeforeDomParse | Call before dom parse <br> function onBeforeDomParse ({tracker: Tracker, query: string, data: string, responseUrl: string, requestUrl: string} details)
function | (optional) <br> onAfterDomParse | Call after dom parse <br> function onAfterDomParse({tracker: Tracker, query: string, data: string, responseUrl: string, requestUrl: string, $dom: $(DocumentFragment)} details)
TorrentSelector | torrentSelector | Object with torrent rows
function | (optional) <br> onGetListItem | Call when match torrentSelector <br> function onGetListItem({tracker: Tracker, query: string, data: string, responseUrl: string, requestUrl: string, $dom: $(DocumentFragment), $node: $(Node)} details)
TorrentSelectorHandlers | (optional) <br> onGetValue | Call when some TorrentSelector is matched
TorrentSelectorHandlers | (optional) <br> onSelectorIsNotFound | Call when some TorrentSelector is not found
TorrentSelectorHandlers | (optional) <br> onEmptySelectorValue | Call when TorrentSelector value is empty

## Code
Type | Properties | Description
--- | --- | ---
Search | search | Search object

## API_exKit
API_exKit(Code details)

Type | Properties | Description
--- | --- | ---
Code | details | Tracker code