# HTTP Requests
Summary of all possible HTTP Requests

## Get
**Get all categories**

`GET http://localhost/category`

Returns all hardware categories available


**Get specific category**

`GET http://localhost/category/{categoryName}`

Returns the category that matches the given name


**Get products matching category**

`GET http://localhost/category/{categoryName}/products`

Returns all products for the category that matches the categoryName

For example:
    `GET http://localhost/category/motherboard/products` will return all motherboards


**Get specific product matching category**

`GET http://localhost/hardware/{categoryName}/products/{productId}`

Returns product that matches the ID and harware category
_This still has to be implemented_
