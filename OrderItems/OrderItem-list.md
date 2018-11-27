# Get Order Items

**Url** - **<Your company domain>**.spont.cash/rest-api/v1/order/**<id>**/items/

**Method** - GET

## Parameters....................

## Description
GET method without id returns the list of all the order items.

## Example
**Url** - **<Your company domain>**.spont.cash/rest-api/v1/order/**<id>**/items/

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
    "data" : [
      {
        "id" : 1,
        "order_id" : 3,
        "product_id" : 1,
        "title" : 'test product',
        "quantity" : 4.00,
        "price_total" : 88.00,
        "discount" : 0.00,
        "discount_price" : 0.00,
        "subtotal" : 88.00,
        "is_hidden" : 0.00,
        "hidden_type" : '',
        "production_print" : 0,
        "note" : ''
      },
      {
        "id" : 4,
        "order_id" : 3,
        "product_id" : 2,
        "title" : 'test product',
        "quantity" : 4.00,
        "price_total" : 232.00,
        "discount" : 0.00,
        "discount_price" : 0.00,
        "subtotal" : 232.00,
        "is_hidden" : 0.00,
        "hidden_type" : '',
        "production_print" : 0,
        "note" : ''
      },
    ],
    "pageNo" : 1,
    "limit" : 0,
    "totalPages" : 2,
    "total": 2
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
| Invalid API KEY	  | The generated API key and API key need to match.    |
