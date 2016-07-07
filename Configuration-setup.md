Get APN as described in [push wiki](https://github.com/raix/push/blob/v3.x/docs/ANDROID.md) 
And fill settings.json
```
  "public": {
    "push": {
      "android": {
        "senderID": yyyyyyyyyy
      },

  "push": {
    "gcm": {
      "apiKey": "zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz"
    },

```

Get googleKey and fill
```
  "public": {
    "googleApi" : {
       "key": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
    },
```

Don't forget to provide settings.json when launching meteor
```
meteor --settings settings.json
```