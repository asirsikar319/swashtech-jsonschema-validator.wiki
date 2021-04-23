Welcome to the swashtech-jsonschema-validator wiki!

URL : http://localhost:8090/swashtech-api/api/swashtech/jschema/transformJolt

Request : `{
  "input": {
    "restaurant": {
      "rating": {
        "value": 3
      },
      "address": {
        "value": "India"
      }
    }
  },
  "schema": [
    {
      "operation": "shift",
      "spec": {
        "restaurant": {
          "rating": {
            "value": "Restaurant Rating"
          }
        }
      }
    }
  ]
}`

Response : `{
  "response": {
    "Restaurant Rating": 3
  },
  "status": "Success"
}`