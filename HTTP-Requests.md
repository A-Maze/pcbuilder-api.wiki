# HTTP Requests
Summary of all possible HTTP Requests

## Get
`GET http://localhost/category`

Returns all hardware categories available


`GET http://localhost/category/{categoryId}`

Returns the category that matches the given ID


`GET http://localhost/category/{categoryId}/products

Returns all products for the category that matches the categoryId
For example:
    `GET http://localhost/category/{id_of_motherboard_category}/products` will return all motherboards


`GET http://localhost/hardware/{categoryId}/products/{productId}`

Returns product that matches the ID and harware category
_This still has to be implemented_
