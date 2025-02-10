# HTTP Requests

Simple module allowing you to send HTTP requests. Bye bye os.execute("curl")

Under the hood it's using [libcpr](https://github.com/libcpr/cpr) which (in thereory) means that everything libcpr can do, this lua code can do too.

## Fields

This class doesn't have any fields.

## Methods

* [send](#send)

## send

*Sends HTTP Request*

> *Declaration*

```
HTTPResponse HTTP:send(HTTPRequest request)
```

> *Parameters*

| Type | Name | Description |
| -----| ---- | ----------- |
| [HTTPRequest](https://github.com/xAranaktu/FC-25-Live-Editor/wiki/HTTPRequest) | request | Request to send |

> *Returns*

[HTTPResponse](https://github.com/xAranaktu/FC-25-Live-Editor/wiki/HTTPResponse)

## Examples

> *Simple GET Request*

```
local req = REQUEST:new({
    method = HTTP_GET_REQUEST,
    url = "https://example.com/",
    timeout = 10000 -- 1s
})
local resp = HTTP:send(req)
assert(resp.status_code == 200, string.format("respstatus_code %d != 200", resp.status_code))
print(resp.text)
```
```
<!doctype html>
<html>
<head>
    <title>Example Domain</title>

    <meta charset="utf-8" />
    <meta http-equiv="Content-type" content="text/html; charset=utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <style type="text/css">
    body {
        background-color: #f0f0f2;
        margin: 0;
        padding: 0;
        font-family: -apple-system, system-ui, BlinkMacSystemFont, "Segoe UI", "Open Sans", "Helvetica Neue", Helvetica, Arial, sans-serif;
        
    }
    div {
        width: 600px;
        margin: 5em auto;
        padding: 2em;
        background-color: #fdfdff;
        border-radius: 0.5em;
        box-shadow: 2px 3px 7px 2px rgba(0,0,0,0.02);
    }
    a:link, a:visited {
        color: #38488f;
        text-decoration: none;
    }
    @media (max-width: 700px) {
        div {
            margin: 0 auto;
            width: auto;
        }
    }
    </style>    
</head>

<body>
<div>
    <h1>Example Domain</h1>
    <p>This domain is for use in illustrative examples in documents. You may use this
    domain in literature without prior coordination or asking for permission.</p>
    <p><a href="https://www.iana.org/domains/example">More information...</a></p>
</div>
</body>
</html>
```