Here you will find all the endpoints link to Airline elements: ( All endpoints will return a JSON )

## GET 

`http://localhost:8080/airline/`

Will return all airline in the database 

`http://localhost:8080/airline/{id:\d+}`

Will return a specific airline based on its `id`. If no flight found, it will return an empty JSON.

## POST 

`http://localhost:8080/airline/`

Will create an airline in the database if all elements from the list below are provided : 
* **code**: Airline's code
* **name**: Airline's name

## PUT 

`http://localhost:8080/airline/{id:\d+}`

Will update an airline in the database if a correct `id` is provided, and one element of the list below : 
* **code**: Airline's code
* **name**: Airline's name

## DELETE 

`http://localhost:8080/airline/{id:\d+}`

Will delete an airline in the database if a correct `id` is provided