# Get Account Details

**Url** - **<Your company domain>**.spont.cash/rest-api/v1/accounts/**<id>**

**Method** - GET

## Parameters

| Attributes        | Type         	 | Value 					  |	Description			| Required		     |
| ------------------|:--------------:|-----------------:|----------------:|-----------------:|
| id		            | id      			 | 1                | Account id      |	Optional		     |
| name              | string       	 | Account1         | Name	          |	Yes	             |
| email			        | string         | account1@demo.com| Email address   |	Optional - unique|
| street		        | string         | Weesperstraat    | Street	address	|	Optional		     |
| street_number     | string/number  | 61-105			      | Street number		|	Optional		     |
| city              | string		     | Amsterdam        | City		        |	Optional		     |
| state             | string		     | Noord-Holland    | State		        |	Optional		     |
| country           | string		     | The Netherlands  | Country 		    |	Optional		     |
| postalcode        | string/number  | 1018VN		        | Postal code	    |	Optional	       |
| custom_value			| string         | 1250			        | Custom value    |	Optional	       |

## Description
GET method with id returns only the full account details of the specified
account.

## Example
**Url** - **<Your company domain>**.spont.cash/rest-api/v1/accounts/**<id>**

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
      "country" : "The Netherlands",
      "state" : "Noord-Holland",
      "street_number" : "61-105",
      "postalcode" : "1018VN",
      "custom_value" : "1250",
      "id" : "1",
      "discount" : "0.00",
      "image" : "",
      "email" : "account1@demo.com",
      "name" : "Account1",
      "street" : "Weesperstraat",
      "active" : "1",
      "has_discount" : "0",
      "city" : "Amsterdam",
      "balance" : "0",
      "type" : ""
   }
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
