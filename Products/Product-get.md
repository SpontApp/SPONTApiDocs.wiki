# Get Product

**Url** - **<Your company domain>**.spont.cash/rest-api/v1/products/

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
| description	      | string   	| Wit						| Product description	|	Optional	|
| order_number 			| integer		| 1 						| Order number				| Yes				|


## Description
GET method without id returns the list of all the products.

## Example
**Url** - **<Your company domain>**.spont.cash/rest-api/v1/products/

## Request
```
//header
{
  "api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
}
```
## Response
```
{
	"success" : 1,
	"errors" : [],
	"result" : {
		"data" : [
         {
            "description" : "",
            "name" : "Table",
            "vat_level" : "21.00",
            "id" : "1",
            "price" : "33.06",
            "category_id" : "1",
            "order_number" : "1",
            "is_dynamic_price" : "1",
            "barcode" : "7640162697170",
            "price_incl" : "40.00"
         },
		],
		"pageNo" : 1,
		"limit" : 0,
		"totalPages" : 1,
		"total": 1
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
