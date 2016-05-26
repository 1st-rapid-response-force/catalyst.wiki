The Catalyst API allows for other services to query 1st RRF service to obtain information for services.
# API
## Training
### Post Range Qualification
**Route:** /api/training/ranges  
Returns "Success" 200 (if saved successfully) or "No User Found with that Steam ID" and HTML Response Code 422
```json
{ 
    "steam_id": "765... Steam ID", 
    "range" : "Pistol/Rifle",
    "score": 55,
    "scoreMax": 60,
    "weapon": "SCAR_H 70"
}
```
## VPF
#### Validate 1st RRF Member
**Route:** api/vpf/validate/{steam_id}  
Returns JSON object  
```json
{ 
    "steam_id": "765... Steam ID",  
    "member": "true/false", 
}
```  

### Loadout
#### Get Loadout
**Route:** /api/loadout/{steam_id}  
Returns JSON object  
```json
{ 
    "steam_id": "765... Steam ID",  
    "vpf_name": "RNK. Last.F",   
    "loadout": [{  
        "id":1,   
        "qualification_id":1,
        "category":"secondary", 
        "name":"No Secondary Weapon", 
        "class_name":"arma_class_name", 
        "storage_image":"cloud",
        "public_image":"Blank_square_wcxmd7",  
        "empty":0,
        "created_at":"2015-08-04 06:30:28",  
        "updated_at":"2015-08-04 06:30:28",   
        "pivot":{  
            "vpf_id":1,  
            "loadout_id":2  
        }}]
}
```
The Important Fields are category and class_name  
    
### Qualifications  
#### Get Qualifications
**Route:** /api/qualification/{steam_id}  
Returns JSON object  
```json
{
    "id":1,
    "name":"Expert Marksman",
    "storage_image":"cloud",
    "public_image":"awards_01_tdjlzg",
    "description":"Given for a 58+\/60 on the Rifle Range Course",
    "promotionPoints":10,
    "created_at":"2015-08-03 10:13:35",
    "updated_at":"2016-04-24 11:24:07",
    "pivot":{"vpf_id":1,"qualification_id":1,"date_awarded":"2016-04-23"}},
{
    "id":5,
    "name":"1st RRF - Member",
    "storage_image":"cloud",
    "public_image":"patch_xvxndf",
    "description":"Enlisted into the 1st RRF",
    "promotionPoints":0,
    "created_at":"2015-08-04 14:51:52",
    "updated_at":"2015-08-04 14:51:52",
    "pivot":{"vpf_id":1,"qualification_id":5,"date_awarded":"2015-08-04"}},
{
    "id":6,
    "name":"11B - Qualification",
    "storage_image":"cloud",
    "public_image":"eucon25kkexdf6bsxnbm",
    "description":"Given to members who complete the AIT 11B Infantry Course",
    "promotionPoints":5,
    "created_at":"2015-08-04 16:01:46",
    "updated_at":"2015-08-04 16:01:47",
    "pivot":{"vpf_id":1,"qualification_id":6,"date_awarded":"2015-08-04"}
}
```  
  