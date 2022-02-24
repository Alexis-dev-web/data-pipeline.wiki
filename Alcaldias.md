* Get vehicles 

  ### Endpoint
   ```
     "GET": "/apiV1/vehicles" 
   ```
  ### Params
   ```
    "search": "ALCALDIA" //optional
    "alcaldia_id": "" //optional
   ```
  ### Response  
    1.- Successful
      "code": 200,
      "response": {
          "data": {
              [
                "alcaldia_id": "Integer",
                "created_at": "datetime",
                "geographic_point": "string",
                "id": "Integer",
                "position_speed": "Integer",
                "trip_id": "Integer",
                "trip_route_id": "Integer",
                "trip_schedule_relationship": "Integer",
                "trip_start_date": "Integer",
                "updated_at": "datetime",
                "vehicle_current_status": "Integer",
                "vehicle_id": "Integer",
                "vehicle_label": "Integer"
              ]
          }
      }
    2.- Failure (Bad Request) 
      "code": 400, 
      "example": {
          "message": "Error message"
      }

