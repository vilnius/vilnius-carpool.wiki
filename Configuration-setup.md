Get APN as described in [push wiki](https://github.com/raix/push/blob/v3.x/docs/ANDROID.md) and fill `senderID`, `apiKey`.

Get google API browser key and fill `key`
Sample settings.json
```
{
  "public": {
    "environment": "dev",
    "googleApi" : {
       "key": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
    },
    "push": {
      "android": {
        "senderID": yyyyyyyyyyyy
      },
      "badge": true,
      "sound": true,
      "alert": true,
      "vibrate": true
    },
    "tripsHistoryPeriod":1800000
  },

  "admin": {
    "username":"admin@tiktai.lt",
    "password":"oooooooo"
  },

  "push": {
    "gcm": {
      "apiKey": "zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz"
    },
    "production": false
  },

  "oauth": {
    "google":{
      "service": "google",
      "clientId": "iiiiiiiiiiiiiiiiiiiiiiiiii.apps.googleusercontent.com",
      "secret": "sssssssssssssssssssss"
    },
    "facebook":{
      "service": "facebook",
      "appId": "11111111111111111",
      "secret": "ffffffffffffffffffffffffffffff"
    }
  }
}
```

Don't forget to provide settings.json when launching meteor
```
meteor --settings settings.json
```