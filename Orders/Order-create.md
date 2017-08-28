# Create Order

**Url** - **<Your company domain>**.spont.cash/rest-api/v1/orders/

**Method** - POST

## Parameters...............................

| Attributes      | Type      | Value 				|	Description					| Required	|
| ----------------|:---------:| -------------:|--------------------:|----------:|
| id              | integer
| account_id      | integer
| title           |
| code            |
| payment_type    |
| custom_payment  |
| total           |
| total_excl      |
| subtotal_excl   |
| status          |
| discount        |
| send_email      |
| table_spot      |
| balance_amount  |
| discount_amount |
| note            |
| is_credit       |
| email           |
| table_id        |

## Description
The POST method is used to create an order.

## Example
**Url** - **<Your company domain>**.spont.cash/rest-api/v1/orders/

### Request
```
//header
{
	"api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
}

//data
{
	"id": "Open",
	"account_id": "ORD-1",
	"title": 1,
	"code": "€ 10.-",
	"payment_type": "21",
	"custom_payment": "€12.10",
	"total":"45",
	"total_excl": context.account[0],
	"subtotal_excl": "Loreum ipsum dolar sit amet",
	"status": context.team[0],
	"discount": "Order1",
	"send_email": "12",
	"table_spot": createdDate,
	"balance_amount": createdDate,
	"discount_amount": "...",
  "note" = "...",
  "is_credit" = "...",
  "email" = "...",
  "table_id" = "..."
}
```

### Response
```
{
  "success": 1,
  "errors": [],
  "result": {
    "id": "Open",
    "account_id": "ORD-1",
    "title": 1,
    "code": "€ 10.-",
    "payment_type": "21",
    "custom_payment": "€12.10",
    "total":"45",
    "total_excl": context.account[0],
    "subtotal_excl": "Loreum ipsum dolar sit amet",
    "status": context.team[0],
    "discount": "Order1",
    "send_email": "12",
    "table_spot": createdDate,
    "balance_amount": createdDate,
    "discount_amount": "...",
    "note" = "...",
    "is_credit" = "...",
    "email" = "...",
    "table_id" = "..."
  }
}
```

## Errors
For example, if the name of an order and price excluding vat are invalid, errors will be shown:

### Request
```
//header
{
  "api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
}

//data
{
  "title": "",
  "total_excl":""
}
```

### Response
```
{
	"success": 0,
	"result": "",
	"errors": [
		"Invalid price excluding vat",
		"Title is required field"
	]
}
```

## Error Messages..................

The possible errors for this API call are listed below.

|	Errors       					|	Explanation																						|
| ------------------				|------------------------------------------------------													|
| 	Title is required field			|  For an order title is required field. If the title is not specified, error will be displayed					|
| 	Price excluding Vat is required	|  Price excluding vat is mandatory for an order. If price is not entered, it results in error. eg: 45.20        		|
| 	Invalid price excluding vat		|  Price excluding vat value accepts only +ve values. If -ve values are entered, error will be displayed. eg: 55   	|
| 	Invalid product status			|  Order status should be either "active" or "Inactive". If product status is not selected, it results in error.        |
| 	Invalid teamid					|  If the team id is not valid, error will be displayed. eg -  context.team[0]									|
| 	Invalid product number			|  Product number should be +ve value. If it has -ve value, it results in error. eg: 12     						|
|	Invalid API KEY				|  If the generated API KEY and the API KEY that is specified don't match, then it results in invalid API KEY		|
