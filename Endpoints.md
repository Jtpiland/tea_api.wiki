## Add Subscription to Customer Endpoint 

### <ins>Endpoint</ins> 
  `post /api/v1/customers/:customer_id/customer_subscriptions`

  * Example: 
    
     * Request `post /api/v1/customers/2/customer_subscriptions` 

           * Headers: { Content-Type = application/json }
           * Body:
              ```json
                 {
                   "customer_id": 2,
                   "subscription_id" : 1, 
                   "status": 0
                  }
               ```

     * Response:
       ```json 
           {
             "data": [
                 {
                  "id": "1",
                  "type": "subscription",
                  "attributes": {
                       "title": "Herbal",
                       "price": "15",
                       "status": "available",
                       "frequency": "weekly"
                       }
                    }
                  ]
                }
             ...
            ]
          }

### Cancel Customer's Subscription Endpoint 

### <ins>Endpoint</ins>
  `patch /api/v1/customers/:customer_id/customer_subscriptions/:customer_subscription_id`

  * Example: 
   
     * Request: `patch /api/v1/customers/2/customer_subscriptions/12` 

           * Headers: { Content-Type = application/json }
           * Body:
              ```json
                 {
                   "customer_id": 2, 
                   "subscription_id": 1,
                   "status": "cancelled"
                 }
              ```
        
     * Response: 
       ```json 
            {
              "data": [
                  {
                    "id": "12",
                    "type": "customer_subscription",
                    "attributes": {
                       "customer_id": 2,
                       "subscription_id": 1,
                       "status": "cancelled",
                       "subscription": {
                           "id": 1,
                           "title": "Herbal",
                           "price": "15",
                           "status": "available",
                           "frequency": "weekly",
                           "created_at": "2021-11-09T23:50:46.283Z",
                           "updated_at": "2021-11-09T23:50:46.283Z"
                         }
                       }
                     }, 
                   ... 
                  ]
                }

## Customer's Subscriptions Endpoint 

### <ins>Endpoint</ins>
  `get /api/v1/customers/:customer_id/subscriptions`
 
  * Example: 
    
     * Request: `get /api/v1/customers/1/subscriptions`

     * Response: 
       ```json 
           {
             "data": [
               {
                 "id": "1",
                "type": "customer_subscription",
                "attributes": {
                    "customer_id": 1,
                    "subscription_id": 1,
                    "status": "active",
                    "subscription": {
                       "id": 1,
                       "title": "Herbal",
                       "price": "15",
                       "status": "subscribed",
                       "frequency": "weekly",
                       "created_at": "2021-11-09T23:50:46.283Z",
                       "updated_at": "2021-11-09T23:50:46.283Z"
                       }
                     }
                   }
                 ]
              }