Welcome to the crypto-watchdog wiki!

# Custom Hooks

- Provide your REST webhook url (CUSTOM_CHANNEL_HOOK) to active custom webhook feature. 
- Always refer to the [CustomHook model](https://raw.githubusercontent.com/Huseyinnurbaki/crypto-watchdog/master/src/modules/notify/dto/custom-hook.model.ts)
- You will receive array of CustomHook model inside data object.
- There are 3 modes
- Healthy CustomHook model, includes information about the cryptocurrency.
- Warn is used to display messages such as "there is a newer version". Warnings will include only source & warnMessage field.
- Error is used to display errors such as misconfigurations etc. Errors will include only source & errorMessage field.
- If data is empty, no message will be published until next query.
- You will not receive information or error messages for the features you did not activate.

> Open an issue if your services require any authentication placed in header.

## Example of a healthy, warning & error models.



```JSON
data: [
{
"errorMessage":"",
"name":"Pirate Chain",
"price":"7.08000000",
"priceChangePercentage1h":"-26.42",
"priceChangePercentage24h":"-3.93",
"source":"Coin Gecko",
"symbol":"ARRR",
"warnMessage":""
},
{
"errorMessage":"",
"name":"",
"price":"",
"priceChangePercentage1h":"",
"priceChangePercentage24h":"",
"source":"Crypto Watchdog",
"symbol":"",
"warnMessage":"Newer version avaliable !"
},
{
"errorMessage":"Check your configs",
"name":"",
"price":"",
"priceChangePercentage1h":"",
"priceChangePercentage24h":"",
"source":"Coin Market Cap",
"symbol":"",
"warnMessage":""
}]
```
