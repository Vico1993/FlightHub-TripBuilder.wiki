Here you will find all the endpoints link to Airport elements: ( All endpoints will return a JSON )

## GET 

`http://localhost:8080/airport/`

Will return all airport in the database 

`http://localhost:8080/airport/{id:\d+}`

Will return a specific airport based on its `id`. If no Airport found, it will return an empty JSON.

## POST 

`http://localhost:8080/airport/`

Will create an airport in the database if all elements from the list below are provided : 
* **code**: Airport's Code
* **cityCode**: Airport's city code
* **name**: Name of the Airport
* **city**: City of the Airport
* **countryCode**: Country Code of the Airport
* **regionCode**: Region code of the Airport
* **latitude**: Latitude of the Airport
* **longitude**: Longitude of the Airport
* **timezone**: Timezone of the Airport

## PUT 

`http://localhost:8080/airport/{id:\d+}`

Will update an airport in the database if a correct `id` is provided, and one element of the list below : 
* **code**: Airport's Code
* **cityCode**: Airport's city code
* **name**: Name of the Airport
* **city**: City of the Airport
* **countryCode**: Country Code of the Airport
* **regionCode**: Region code of the Airport
* **latitude**: Latitude of the Airport
* **longitude**: Longitude of the Airport
* **timezone**: Timezone of the Airport

## DELETE 

`http://localhost:8080/airport/{id:\d+}`

Will delete an airport in the database if a correct `id` is provided