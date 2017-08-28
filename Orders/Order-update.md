# Update Product

**Url** - **<Your company domain>**.spont.cash/rest-api/v1/orders/**<id>**

**Method** - PUT

## Parameters..............................

## Description
PUT method with id is used to update the details of the specified order.   
Only the attributes that require an update can be passed as an request.

## Example
**Url** - **<Your company domain>**.spont.cash/rest-api/v1/orders/**<id>**

### Request:
```
//header
{
	"api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
}

//data
{
	"total": "400"
}
```

### Response:.........................................
```
{
  "success" : 1,
  "errors" : [],
  "result" : {
    "total_excl" : 0.01,
    "email" : "",
    "balance_amount" : "0.00",
    "account_id" : "0",
    "table_spot" : "0",
    "custom_payment" : "",
    "payment_type" : "pin",
    "note" : "",
    "is_credit" : "0",
    "id" : 21,
    "total" : 0.01,
    "discount_amount" : 0,
    "table_id" : "0",
    "status" : "S",
    "code" : "20160021",
    "title" : "",
    "discount" : "0.00",
    "send_email" : "1",
    "subtotal" : 0.01,
    "subtotal_excl" : 0.01
  }
}

```

## Errors
For example, if the id and the total are invalid, errors will be shown:

### Request:.............
```
//header
{
  "api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
}

//data
{
  "total": "13e",
}
```

### Response:......................
```
{
   "success" : 0,
   "errors" : [
      "Id is invalid",
      "Total is invalid"
   ],
   "result" : ""
}
```

## Error Messages........................
The possible errors for this API call are listed below.

|	Errors       					| Explanation																							|
| ------------------				|------------------------------------------------------														|
| 	Invalid id						|  If the given id is not valid, error will be displayed.       	 												|
| 	Id is required	field			|  To update the details of the product, id is required. If id is not specified, it results in error      					|
| 	Title is required field			|  For a product, title is mandatory. If title is not specified error will be displayed.								|
| 	Price excluding Vat is required	|  Price excluding vat is the required field and if it is not specified, error will be displayed.						|
| 	Invalid price excluding vat		|  Price excluding vat accepts +ve values. If -ve values are specified, it results in error.  							|
| 	Invalid product status			|  The status of the product is either active or inactive. If the status is not a valid status, then it results in error.	|
| 	Invalid teamid					|  Team id should be valid. If it is not a valid team id it results in error. eg -  context.team[0]						|
| 	Invalid API KEY				|  If the generated API KEY and the API KEY that is specified don't match, then it results in invalid API KEY			|
