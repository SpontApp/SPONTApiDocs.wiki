# Get Order List

**Url** - **<Your company domain>**.spont.cash/rest-api/v1/orders/

**Method** - GET

## Parameters....................

## Description
GET method without id returns the list of all the orders.

## Example
**Url** - **<Your company domain>**.spont.cash/rest-api/v1/orders/

## Request
```
//header
{
  "api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
}
```
## Response....................................................
```
{
  "success" : 1,
  "errors" : [],
  "result" : {
    "limit" : null,
    "total" : null,
    "data" : null,
    "totalPages" : null,
    "pageNo" : null
  }
}
```

## Errors
For example, if the API KEY is invalid, an error will be shown:

### Request:
```
//header
{
  "api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8ee
}
```

### Response:
```
{
	"success" : 0,
	"errors" : [
		"Access Denied. Invalid api key"
	],
	"result" : {}
}
```

## Error Messages
The possible error for this API call is listed below.

|	Error       			|	Explanation			       													     	|
|:------------------|:------------------------------------------------------|
| Invalid API KEY	  | The generated API key and API key need to match.      |
