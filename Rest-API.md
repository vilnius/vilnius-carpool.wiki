
Following resources are exposed through REST api:
[![](https://raw.githubusercontent.com/vilnius/vilnius-carpool/master/docs/umlPics/1cl-rest-api.png)](https://raw.githubusercontent.com/vilnius/vilnius-carpool/master/docs/umlPics/1cl-rest-api.png)


# Authentication
To access most of the resources token is required. Process of getting it:
[![](https://raw.githubusercontent.com/vilnius/vilnius-carpool/master/docs/umlPics/7sq-api-authentication.png)](https://raw.githubusercontent.com/vilnius/vilnius-carpool/master/docs/umlPics/7sq-api-authentication.png)

try 
[http://arciau.meteor.com/api/access_token?username=user1@tiktai.lt&password=aaa](http://arciau.meteor.com/api/access_token?username=user1@tiktai.lt&password=aaa)

it returns 
`{"id":"unRmgGNu5EqWFKLqW","token":"iHpAUpliFUNPjdJzQpYfFMkDAjaFLmOwmm_QxAVTBiW"}`
where 
id - userId
token - access token

# Resources

## Accounts

For registering new users

POST http://arciau.lt/api/account

with body data

`username: should be user email`

`password: user's password`

`name: Users name to be displayed`

## Location
This means doing i.e. GET 
http://arciau.lt/api/user/userId/location&access_token
where 
access_token should be retrieved by authentication 


`
{"loc":[25.26246500000002,54.6779097],"time":"2016-03-08T04:47:43.860Z","user":"HX8jY2bnYWGoHB7Em"}
` 

is returned

POST /api/user/:userId/location

with body json 

`
{"loc":[25.26246500000002,54.6779097]}
`
Stores data for the userId