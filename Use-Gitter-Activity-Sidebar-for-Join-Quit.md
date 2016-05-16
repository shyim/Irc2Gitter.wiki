You can also use the Gitter Activity to display when a user joins or leave the room. You need only a Activity Url for our Channel. 

1. Go to [Web Gitter](https://gitter.im) and click on our Channel.
2. Click on Room Settings and on Notifications
3. Click on "Custom" and copy our Webhook Url
4. Add gitterActivityUrl to our channel and fill the Webhook Url als value
5. Restart Gitter Bot

Example Configuration:
```json
"channels": [
      {
        "ircChannel": "#gitter-bot-test",
        "gitterChannel": "shyim/test-irc-bridge",
        "gitterActivityUrl": "https://webhooks.gitter.im/e/f334ad396cc906c862af"
      }
]
```



### Screenshots
![Notifications](http://i.imgur.com/VAMM46f.png)
![Custom-Service](http://i.imgur.com/YUyX64I.png)
![Webhook-Uri](http://i.imgur.com/gfA8sXA.png)