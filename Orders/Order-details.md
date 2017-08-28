# Get Order Details

**Url** - **<Your company domain>**.spont.cash/rest-api/v1/orders/**<id>**

**Method** - GET

## Parameters................................................


## Description
GET method with id returns only the full order details of the specified
order.

## Example
**Url** - **<Your company domain>**.spont.cash/rest-api/v1/orders/**<id>**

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
     "result" : {
        "table_id" : "0",
        "account_id" : "0",
        "status" : "P",
        "balance_amount" : "0.00",
        "discount_amount" : "0.00",
        "table_spot" : "0",
        "payment_type" : "cash",
        "subtotal" : "100.00",
        "title" : "",
        "id" : "2429",
        "total_excl" : "94.34",
        "discount" : "0.00",
        "code" : "20170000424",
        "is_credit" : "0",
        "custom_payment" : "",
        "send_email" : "0",
        "note" : "",
        "email" : "",
        "total" : "100.00",
        "subtotal_excl" : "94.34"
     },
     "errors" : []
}
```

## Errors
For example, if the id of an account is invalid, an error will be shown:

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
    "Invalid request"
  ]
}
```

### Error Messages
The possible errors for this API are listed below.

|	Error       			|	Explanation			       													     	|
|:------------------|:------------------------------------------------------|
| Invalid id				| The id needs to be valid, e.g.: 1.                    |
| Id is required    | Id needs to be specified.                             |
| Invalid API KEY	  | The generated API key and API key need to match.      |
