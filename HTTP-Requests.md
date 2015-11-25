# HTTP Requests
Summary of all possible HTTP Requests

## GET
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

`GET http://localhost/category/{categoryName}/product/{key}`

Returns product that matches the key and harware category. The key can either be the product's ID, EAN or SKU.

## POST
**Create product**

`POST http://localhost/category/{categoryName}/product`

Post JSON to create a new product.


**Update product**

`POST http://localhost/category/{categoryName}/product/{key}`

Update the product that matches the key. The key can either be the product's ID, EAN or SKU
