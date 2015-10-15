# HTTP Requests
Summary of all possible HTTP Requests

## Get
`GET http://localhost/hardware`

Returns all hardware categories available


`GET http://localhost/hardware/{categoryName}`

Returns all hardware for a certain category

For example:
    `GET http://localhost/hardware/motherboard` will return all motherboards


`GET http://localhost/hardware/{categoryName}/{productID}`

Returns product that matches the ID and harware category
