# Update Order Item

**Url** - **<Your company domain>**.spont.cash/rest-api/v1/order/**<id>**/items/**<id>**

**Method** - PUT

## Parameters..............................

## Description
PUT method with id is used to update the details of the specified order item.   
Only the attributes that require an update can be passed as an request.

## Example
**Url** - **<Your company domain>**.spont.cash/rest-api/v1/order/**<id>**/items/**<id>**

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
    "order_id" : "102",
	"product_id" : "12",
	"category_id" : "14",
	"user_id" : "1",
	"quantity" : "2.00",
	"price" : "100.00",
	"price_excl" : "100.00",
	"price_total" : "100.00",
	"discount" : "5.00",
	"discount_price" : "5.00",
	"total_discount" : "5.00",
	"total_discount_excl" : "5.00",
	"subtotal" : "95.00",
	"total" : "95.00",
	"vat" : "0.00"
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

|	Errors       					| Explanation																				|
| ------------------				|------------------------------------------------------											|
| 	Invalid id					|  If the given id is not valid, error will be displayed.       	 									|
| 	Id is required	field			|  To update the details of the order item, id is required. If id is not specified, it results in error      	|
| 	Invalid API KEY				|  If the generated API KEY and the API KEY that is specified don't match, then it results in invalid API KEY	|
