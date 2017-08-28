# Get Product Details

**Url** - **<Your company domain>**.spont.cash/rest-api/v1/products/**<id>**

**Method** - GET

## Parameters

| Attributes        | Type      | Value 				|	Description					| Required	|
| ------------------|:---------:| -------------:|--------------------:|----------:|
| id		         	  | integer  	| 1							| Product id        	|	Optional	|
| name		          | string    | Table					| Product name        |	Yes				|
| barcode     			| integer 	| 7640162697170 | Barcode number			|	Optional	|
| price							| double		| 33.06 				| Price excl. VAT			|	Yes				|
| price_incl				| double    | 40 						| Price incl. VAT			|	Yes				|
| vat_level					| double   	| 21						| VAT tariff					|	Yes  			|
| is_dynamic_price	| integer   | 0							| Variable price			|	Optional	|
| category_id				| integer  	| 1 						| Category ID					|	Optional	|
| description	      | string   	| White					| Product description	|	Optional	|
| order_number 			| integer		| 1 						| Order number				| Yes				|

## Description
GET method with id returns only the full product details of the specified
product.

## Example
**Url** - **<Your company domain>**.spont.cash/rest-api/v1/products/**<id>**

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
	"result" : {
		"name" : "table",
		"barcode" : "7640162697170",
		"price" : "33.06",
		"price_incl" : "40",
		"vat_level" : "21",
		"is_dynamic_price" : "0",
		"category_id" : "1",
		"description" : "1250",
		"order_number" : "1"
	}
}
```

## Errors
For example, if the id of a product is invalid, an error will be shown:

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
  "success": 0,
  "result": "",
  "errors": [
    "Invalid id"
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
