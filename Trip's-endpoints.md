Here you will find all the endpoints link to Trips: ( All endpoints will return a JSON )

## GET 

`http://localhost:8080/trip/`

Will return nothing unless you give some specifics filter like:
* **departureAirport**: it's the Airport Code you want to start your trip
* **arrivalAirport**: it's the Airport Code you want to end your trip
* **departureTimeAfter**: If you want to leave after a specific time ( like 06:00 )
* **departureTimeBefore**: If you want to leave before a specific time ( like 19:00 )
* **airline**: If you want to leave with a specific airline company
* **round-trip**: If you want to do a round-trip. If so, the system will find a flight back to come back to your `departureAirport`
