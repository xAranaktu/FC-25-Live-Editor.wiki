# HTTPResponse

Response table returned by [HTTP Request](https://github.com/xAranaktu/FC-25-Live-Editor/wiki/LUA-API-v2-HTTP-Requests)

| Type | Name | Description |
| -----| ---- | ----------- |
| string | text | The body of the HTTP response |
| string | raw_header | The raw header string |
| string | status_line | The status line of the response |
| string | reason | The reason for the status code |
| string | error | The error message |
| [__int32](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) | status_code | [HTTP Response Status Code](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) |
| [__int32](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) | redirect_count | How many redirects occurred |
| [double](https://learn.microsoft.com/en-us/cpp/cpp/data-type-ranges?view=msvc-170) | elapsed | The total time of the request in seconds |
| table | header | A map-like collection of the header fields |
| table | cookies | A map-like collection of the cookies fields |
