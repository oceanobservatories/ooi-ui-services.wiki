## Create new watch (if none are open)
`curl -i --user admin:admin -XPOST http://localhost:4000/watch`
#### Creates:
    {
      "end_time": null,  
      "id": 3,  
      "start_time": "2015-01-23T19:20:02.907841",  
      "user": {  
      "email": "ooi@asascience.com",  
      "first_name": "Ad",  
     "last_name": "Min"  
     }  
    }

## Close watch
`curl -i --user admin:admin -XPUT http://localhost:4000/watch/<watch_id>`
#### Creates:
    ... end_time : Current date
