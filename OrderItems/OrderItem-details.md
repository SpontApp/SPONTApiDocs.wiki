# Get Order Item Details

**Url** - **<Your company domain>**.spont.cash/rest-api/v1/order/**<id>**/items/**<id>**

**Method** - GET

## Parameters................................................


## Description
GET method with id returns only the full order item details of the specified
order.

## Example
**Url** - **<Your company domain>**.spont.cash/rest-api/v1/order/**<id>**/items/**<id>**

### Request:
```
	//header
	{
		"api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
	}
```

### Response:...........................................
```
{
     "success" : 1,
     "errors" : [],
     "result" : {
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
}
```

## Errors
For example, if the id of an order is invalid, an error will be shown:

### Request:
```
//header
{
  "api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
}
```

### Response:..................................................
```
{
  "success": 0,
  "result": "",
  "errors": [
    "Invalid order ID"
  ]
}
```

### Error Messages
The possible errors for this API are listed below.

|	Error       			|	Explanation			       		|
|:------------------|:------------------------------------------------------|
| Invalid order ID			| The id needs to be valid, e.g.: 1.     |
| Id is required    | Id needs to be specified.                             |
| Invalid API KEY	  | The generated API key and API key need to match.    |
