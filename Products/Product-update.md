# Doesn't work...

# Update Product

**Url** - **<Your company domain>**.spont.cash/rest-api/v1/products/**<id>**

**Method** - PUT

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
PUT method with id is used to update the details of the specified product.   
Only the attributes that require an update can be passed as an request.

## Example
**Url** - **<Your company domain>**.spont.cash/rest-api/v1/products/**<id>**

### Request:
```
//header
{
	"api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
}

//data
{
	"name": "Product_new",
	"price": "400"
}
```

### Response:
```
{
  "success" : 1,
  "errors" : [],
  "result" : {
    "id" : 60
  }
}

```

## Errors
For example, if the id and the price are invalid, errors will be shown:

### Request:
```
//header
{
  "api-key": pLBhQ7ihuM0JXNVI7ixDQwP7BlAa7XCxgk4Sxg58S2DaohZN6NULvKxQpKOskzE8
}

//data
{
  "email": "account1@demo.com",
  "phone": "+31624"
}
```

### Response:
```
{
   "success" : 0,
   "errors" : [
      "Email already exists",
      "Invalid phone number"
   ],
   "result" : ""
}
```

## Error Messages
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
