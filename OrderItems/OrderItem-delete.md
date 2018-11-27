# Delete Order Item

**Url** - **<Your company domain>**.spont.cash/rest-api/v1/order/**<id>**/items/**<id>**

**Method** - DELETE

## Parameters...............

## Description
DELETE method is used to delete the specified order item.  

## Example
**Url** - **<Your company domain>**.spont.cash/rest-api/v1/order/**<id>**/items/**<id>**

### Request:
```
//header
{
  "api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
}
```

### Response:
```
{
  "success" : 1,
  "errors" : [],
  "result" : {}
}
```

## Errors
For example, if the id of an order item is invalid, an error will be shown:

### Request:
```
//header
{
  "api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8e
}
```

### Response:
```
{
  "success": 0,
  "errors": [
    "Invalid id"
  ],
  "result": ""
}
```

## Error Messages
The possible errors for this API call are listed below.

|	Error       			|	Explanation			                |
|:------------------|:------------------------------------------------------|
| Invalid id				| The id needs to be valid, e.g: 1.           |
| Id is required    | Id needs to be specified.                             |
| Invalid API KEY	  | The generated API key and API key need to match.    |
