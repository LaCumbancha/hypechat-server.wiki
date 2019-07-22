Our service provides you the possibility to add your customizable bot in your team's channels. To achieve this, you should provide a name for the bot and a callback URL to interact with it. We will then execute a POST request to the given URL, with the following body:

```json
{
    "params": "The given params in the bot call",
    "user_id": "Integer",
    "chat_id": "Integer",
    "team_id": "Integer"
}
```

Also, we'll provide you with an authentication header (X-Auth-Token). This will allow your external application to send messages through our API, through the **/teams/messages** endpoint. For further information, go check it in the [API section](https://github.com/MaxiSuppes/hypechat-server/wiki/API#1-send-direct-message-secure-action)!