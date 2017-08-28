# Delete Product

**Url** - **<Your company domain>**.spont.cash/rest-api/v1/products/**<id>**

**Method** - DELETE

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
DELETE method is used to delete the specified product.  

## Example
**Url** - **<Your company domain>**.spont.cash/rest-api/v1/products/**<id>**

### request
```
//header
{
	"api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
}
```

### Response
```
{
  "success" : 1,
  "errors" : [],
  "result" : {}
}
```

## Errors
For example, if the id of an account is invalid, an error will be shown:

### Request
```
//header
{
  "api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
}
```

### Response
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

|	Error       			|	Explanation			       													     	|
|:------------------|:------------------------------------------------------|
| Invalid id				| The id needs to be valid, e.g.: 1.                    |
| Id is required    | Id needs to be specified.                             |
| Invalid API KEY	  | The generated API key and API key need to match.      |
