# Create Order Item

**Url** - **<Your company domain>**.spont.cash/rest-api/v1/order/**<id>**/items/

**Method** - POST

## Parameters

| Attributes      | Type      | Value                 |    Description                    | Required    |
| ----------------|:---------:| -------------:|--------------------:|----------:|
| id              | integer  |    1          |            OrderItem id                   |           Yes
| order_id      | integer   |   1             |         Order id          |                  Yes
| product_id           | integer    |      1             |       Product Id                  |               Yes  |
| category_id            | integer     |  1      |      Category Id                |                                                  Optional
| user_id    | integer  |     1             |      User Id        |                                          Optional
| parent_id  | integer             | 1  |             Parent Id         |                                      Optional
| title           | string  |     Test           |          Title           |                      Optional
| quantity      | double    |   10.00              |       Quantity          |                  Optional
| production_quantity   | double    |   10.00                |     Production Quantity       |                  Optional
| price          | double     |  200.00            |      Price             |                   Optional
| price_excl        | double  |     200.00                 |     Price Excl             |                 Optional
| price_total      | double    |   200.00        |    Price Total           |                 Optional
| discount      | double     |     2.00        |            Discount            |                Optional


## Description
The POST method is used to create an order item.

## Example
**Url** - **<Your company domain>**.spont.cash/rest-api/v1/order/**<id>**/items/

### Request
```
//header
{
	"api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
}

//data
{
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
```

### Response
```
{
  "success": 1,
  "errors": [],
  "result": {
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
For example, if the order id and product id is invalid, errors will be shown:

### Request
```
//header
{
  "api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
}

//data
{
  "order_id": "1e",
  "product_id":"1e"
}
```

### Response
```
{
	"success": 0,
	"result": "",
	"errors": [
		"Invalid order ID",
		"Internal server error"
	]
}
```

## Error Messages..................

The possible errors for this API call are listed below.

|	Error       			|	Explanation	   			     	 |
|:------------------|:------------------------------------------------------|
| Invalid order ID				| The id needs to be valid, e.g.: 1.     |               
| Id is required    | Id needs to be specified.                             |
| Internal server error	  | The product id needs to be specified and it should be valid, e.g.: 1. |
| Invalid API KEY	  | The generated API key and API key need to match.    |
