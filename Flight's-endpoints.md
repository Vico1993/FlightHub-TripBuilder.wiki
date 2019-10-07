Here you will find all the endpoints link to FLight elements: ( All endpoints will return a JSON )

## GET 

`http://localhost:8080/flight/`

Will return all flights in the database 

`http://localhost:8080/flight/{id:\d+}`

Will return a specific flight based on its `id`. If no flight found, it will return an empty JSON.

## POST 

`http://localhost:8080/flight/`

Will create a flight in the database if all elements from the list below are provided : 
* **airline**: Airline of the flight
* **number**: flight's number
* **departureAirport**: Departure airport of the flight
* **departureTime**: Departure time of the flight
* **arrivalAirport**: Arrival airport of the flight
* **arrivalTime**: Arrival time of the flight
* **price**: Price of the flight

## PUT 

`http://localhost:8080/flight/{id:\d+}`

Will update a flight in the database if a correct `id` is provided, and one element of the list below : 
* **airline**: Airline of the flight
* **number**: flight's number
* **departureAirport**: Departure airport of the flight
* **departureTime**: Departure time of the flight
* **arrivalAirport**: Arrival airport of the flight
* **arrivalTime**: Arrival time of the flight
* **price**: Price of the flight

## DELETE 

`http://localhost:8080/flight/{id:\d+}`

Will delete a flight in the database if a correct `id` is provided