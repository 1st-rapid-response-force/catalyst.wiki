The Catalyst API allows for other services to query 1st RRF service to obtain information for services.
# API
## Loadout
### Get Loadout
**Route: ** /api/loadout/{steam_id}  
Returns JSON object  
`{  `  
     `"steam_id": "765... Steam ID",  `  
     `"vpf_name": "RNK. Last.F",  `   
     `"loadout": [{  `  
          `"id":1,  `  
          `"qualification_id":1,  `  
          `"category":"secondary",  `  
          `"name":"No Secondary Weapon",  `  
          `"class_name":"arma_class_name",  `  
          `"storage_image":"cloud",  `  
          `"public_image":"Blank_square_wcxmd7",  `  
          `"empty":0,  `  
          `"created_at":"2015-08-04 06:30:28",  `  
          `"updated_at":"2015-08-04 06:30:28",  `  
          `"pivot":{  `  
               `"vpf_id":1,  `  
               `"loadout_id":2  `  
     `}}]}  `
  
The Important Fields are category and class_name