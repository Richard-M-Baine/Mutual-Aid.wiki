# backend database

![schema1 0](https://user-images.githubusercontent.com/65372382/203174691-8c5adbd9-3f67-48a4-96ce-d77edfed34ea.PNG)



## users base url /api/users



## authentication base url /api/auth


## groups base url /api/groups


### get all groups 

full url /api/groups/all

example output

`{

  "groups": [

    {

      "about": "Drop In food pantry.  Also offer help regarding clothing, household goods, and housing assistance.", 

      "created_at": "Tue, 22 Nov 2022 19:21:16 GMT", 

      "founder": 1, 

      "id": 1, 

      "locationID": 1, 

      "name": "Seeds of Service", 

      "private": true, 

      "purpose": "youth and family assistance", 

      "updated_at": "Tue, 22 Nov 2022 19:21:16 GMT"

    }, 

    {
      etc
      
    },

  ]
}`

### Get Group by Id

full url /api/groups/:id

output 

{

  "about": "Drop In food pantry.  Also offer help regarding clothing, household goods, and housing assistance.", 

  "created_at": "Tue, 22 Nov 2022 19:21:16 GMT", 

  "founder": 1, 

  "id": 1, 

  "locationID": 1, 

  "name": "Seeds of Service", 

  "private": true, 

  "purpose": "youth and family assistance", 

  "updated_at": "Tue, 22 Nov 2022 19:21:16 GMT"

}




