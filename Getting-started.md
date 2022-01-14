# Getting Started

## Installing our CLI

To install, type in this command:
```npm i @redcrafter07/eztwitch -g```

This will install our package as a cli. If it's installed, you can test it by typing ```eztwitch``` to your console. 

## Configuring our CLI
Now we will setup the Client-ID and Secret from [your Twitch app console](https://dev.twitch.tv/console/apps) by issuing this command:
```
eztwitch config -i <Your Client ID> -s <Your Secret> -a
```