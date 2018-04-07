## Contents

[Step 1: Download](#step-1-download)

[Step 2: Install](#step-2-install)

[Step 3: Configuration](#step-3-configuration)

* [Minimal configuration](#minimal-configuration)
* [PVE](#pve)
* [PVP](#pvp)

[Step 4: Port Forwarding](#step-4-port-forwarding)

[Step 5: Discord Bot](#step-5-discord-bot)

[Step 6: HTTPS (SSL)](#step-6-https-ssl)

* [Minimal configuration](#minimal-configuration-1)
* [SSL template](#ssl-template)

## Step 1: Download
### Stable

https://github.com/tsebring/ArkBot/releases

### Pre-release built from latest sources
Open as zip-archive or change extension to .zip, binaries are located under tools/.

https://www.myget.org/F/tsebring/api/v2/package/ArkDiscordBot

## Step 2: Install

* Download the latest pre-built binaries (see above).
* Copy defaultconfig.json and name it config.json.
* Open config.json in a text editor and go through each setting and change according to your environment (see below).

## Step 3: Configuration

All configuration settings are documented in [Configuration](https://github.com/tsebring/ArkBot/wiki/Configuration). Reading this through is a good idea - it will let you know what different settings do and what can be changed.

### Minimal configuration

Use one of the `PVE` or `PVP` configurations as a template. In the template you picked change the settings outlined below:

| Key | Description |
|---|---|
| `tempFileOutputDirPath` | Set to an existing directory path where temporary files can be stored. |
| `botToken` | Get a Discord bot authentication token from https://discordapp.com/developers. |
| `steamOpenIdRedirectUri` | Add your public ip or domain. |
| `googleApiKey` | Get a Google API key from https://console.developers.google.com/. |
| `steamApiKey` | Get a Steam API key from http://steamcommunity.com/dev/. |
| `powershellFilePath` | Verify the provided path is valid. Install PowerShell if not already installed. |
| `ssl` | Enabling SSL (HTTPS) is important to protect users against [session hijacking](https://en.wikipedia.org/wiki/Session_hijacking). It is recommended to keep it disabled while getting ARK Bot up and running and to enable it later. |
| `arkMultipliers` | In this section edit all values to match your ARK server settings. |
| `servers` | In this section edit all values to match your ARK server environment. Add or remove additional server instance configurations if necessary. |
| `clusters` | In this section edit all values to match your ARK server environment. Add or remove additional cluster configurations if necessary. |

### PVE

```json
{
  "botId": "arkbot",
  "botName": "ARKBot",
  "botNamespace": "http://www.arkbot.com/",
  "botUrl": "",
  "appUrl": "",
  "enabledChannels": [ "bot-commands" ],
  "infoTopicChannel": "bot-commands",
  "announcementChannel":  "bot-notifications",
  "tempFileOutputDirPath": "C:\\ArkBot\\temp",
  "botToken": "<discord bot token>",
  "steamOpenIdRelyingServiceListenPrefix": "http://+:60002/openid/",
  "steamOpenIdRedirectUri": "http://<your public ip or domain>:60002/openid/",
  "googleApiKey": "<google api key>",
  "steamApiKey": "<steam webapi key>",
  "memberRoleName": "ark",
  "discord": {
    "accessControl": {
      "channels": {
        "public": [ "@everyone", "admin", "developer" ],
        "private": [ "@everyone", "admin", "developer" ]
      },
      "commands": {
        "admin": [ "admin", "developer" ],
        "cloud": [ "admin", "developer" ],
        "rcon": [ "admin", "developer" ],
        "debug": [ "developer" ],
        "commands": [ "@everyone" ],
        "version": [ "@everyone" ],
        "servers": [ "@everyone" ],
        "linksteam": [ "@everyone" ],
        "unlinksteam": [ "@everyone" ],
        "whoami": [ "@everyone" ],
        "disabled": [ "@everyone" ]
      }
    }
  },
  "userRoles": {
    "admin": [ ]
  },
  "accessControl": {
  	"pages": {
		  "home": [ "guest" ],
		  "server": [ "guest" ],
		  "player": [ "guest" ],
		  "admin-server": [ "admin" ]
  	},
  	"home": {
  		"myprofile": [ "user" ],
		  "serverlist": [ "guest" ],
		  "serverdetails": [ "guest" ],
		  "online": [ "guest" ],
		  "externalresources": [ "guest" ]
  	},
  	"server": {
	  	"players": [ "guest" ],
	  	"tribes": [ "guest" ],
	  	"wildcreatures": [ "admin" ],
	  	"wildcreatures-basestats": [ "admin" ],
	  	"wildcreatures-ids": [ "admin" ],
	  	"wildcreatures-statistics": [ "admin" ]
  	},
  	"player": {
		  "profile": [ "guest" ],
		  "profile-detailed": [ "self", "admin" ],
		  "creatures": [ "guest" ],
		  "creatures-basestats": [ "self", "admin" ],
		  "creatures-ids": [ "admin" ],
		  "creatures-cloud": [ "guest" ],
		  "breeding": [ "self", "admin" ],
		  "crops": [ "self", "admin" ],
		  "generators": [ "self", "admin" ],
		  "kibbles-eggs": [ "self", "admin" ],
		  "tribelog": [ "self", "admin" ]
  	},
  	"admin-server": {
	  	"players": [ "admin" ],
	  	"tribes": [ "admin" ],
	  	"structures": [ "admin" ],
	  	"structures-rcon": [ "admin" ]
  	}
  },
  "disableDeveloperFetchSaveData": false,
  "backupsEnabled": false,
  "backupsDirectoryPath": "C:\\ARK Servers\\Backups",
  "discordBotEnabled": true,
  "webApiListenPrefix": "http://+:60001/",
  "webAppListenPrefix": "http://+:80/",
  "webAppRedirectListenPrefix": [
    "http://+:443/"
  ],
  "powershellFilePath": "C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe",
  "useCompatibilityChangeWatcher": true,
  "ssl": {
    "enabled":  false,
    "challengeListenPrefix": "http://+:80/",
    "name": "ark-bot-ssl",
    "password": "secret123",
    "email": "youremail@yourdomain.com",
    "domains": [
      "app.yourdomain.com"
    ],
    "ports": [ 80, 60001 ],
    "useCompatibilityNonSNIBindings":  true
  },
  "arkMultipliers": {
    "eggHatchSpeedMultiplier": 1.0,
    "babyMatureSpeedMultiplier": 1.0,
    "cuddleIntervalMultiplier": 1.0
  },
  "savegameExtractionMaxDegreeOfParallelism":  null,
  "servers": [
    {
      "key": "server1",
      "cluster": "cluster1",
      "saveFilePath": "C:\\ARK Servers\\server1\\ShooterGame\\Saved\\SavedArks\\TheIsland.ark",
      "displayAddress": "myarkserver.domain.com:27015",
      "ip": "127.0.0.1",
      "port": 27015,
      "rconPort": 27020,
      "rconPassword":  "password",
      "serverExecutablePath": "C:\\ARK Servers\\server1\\ShooterGame\\Binaries\\Win64\\ShooterGameServer.exe",
      "serverExecutableArguments":  "TheIsland?listen?Port=7777?QueryPort=27015?RCONPort=27020?RCONEnabled=True?SessionName=Server1?ServerPassword=?ServerAdminPassword=password?SpectatorPassword=password?MaxPlayers=5 -culture=en -nosteamclient -clusterid=cluster1 -ClusterDirOverride=\"C:\\ARK Servers\\cluster1\" -serverkey=server1",
      "steamCmdExecutablePath": "C:\\SteamCmd\\steamcmd.exe",
      "serverInstallDirPath": "C:\\ARK Servers\\server1",
      "usePowershellOutputRedirect": false,
      "disableChatNotificationOnGlobalCountdown": false
    },
    {
      "key": "server2",
      "cluster" :  "cluster1",
      "saveFilePath": "C:\\ARK Servers\\server2\\ShooterGame\\Saved\\SavedArks\\TheIsland.ark",
      "displayAddress": "myarkserver.domain.com:27016",
      "ip": "127.0.0.1",
      "port": 27016,
      "rconPort": 27021,
      "rconPassword":  "password",
      "serverExecutablePath": "C:\\ARK Servers\\server2\\ShooterGame\\Binaries\\Win64\\ShooterGameServer.exe",
      "serverExecutableArguments":  "TheIsland?listen?Port=7779?QueryPort=27016?RCONPort=27021?RCONEnabled=True?SessionName=Server2?ServerPassword=?ServerAdminPassword=password?SpectatorPassword=password?MaxPlayers=5 -culture=en -nosteamclient -clusterid=cluster1 -ClusterDirOverride=\"C:\\ARK Servers\\cluster1\" -serverkey=server2",
      "steamCmdExecutablePath": "C:\\SteamCmd\\steamcmd.exe",
      "serverInstallDirPath": "C:\\ARK Servers\\server2",
      "usePowershellOutputRedirect": false,
      "disableChatNotificationOnGlobalCountdown": false
    }
  ],
  "clusters": [
    {
      "key": "cluster1",
      "savePath": "C:\\ARK Servers\\cluster1"
    }
  ]
}
```

### PVP

```json
{
  "botId": "arkbot",
  "botName": "ARKBot",
  "botNamespace": "http://www.arkbot.com/",
  "botUrl": "",
  "appUrl": "",
  "enabledChannels": [ "bot-commands" ],
  "infoTopicChannel": "bot-commands",
  "announcementChannel":  "bot-notifications",
  "tempFileOutputDirPath": "C:\\ArkBot\\temp",
  "botToken": "<discord bot token>",
  "steamOpenIdRelyingServiceListenPrefix": "http://+:60002/openid/",
  "steamOpenIdRedirectUri": "http://<your public ip or domain>:60002/openid/",
  "googleApiKey": "<google api key>",
  "steamApiKey": "<steam webapi key>",
  "memberRoleName": "ark",
  "discord": {
    "accessControl": {
      "channels": {
        "public": [ "@everyone", "admin", "developer" ],
        "private": [ "@everyone", "admin", "developer" ]
      },
      "commands": {
        "admin": [ "admin", "developer" ],
        "cloud": [ "admin", "developer" ],
        "rcon": [ "admin", "developer" ],
        "debug": [ "developer" ],
        "commands": [ "@everyone" ],
        "version": [ "@everyone" ],
        "servers": [ "@everyone" ],
        "linksteam": [ "@everyone" ],
        "unlinksteam": [ "@everyone" ],
        "whoami": [ "@everyone" ],
        "disabled": [ "@everyone" ]
      }
    }
  },
  "userRoles": {
    "admin": [ ]
  },
  "accessControl": {
  	"pages": {
		  "home": [ "guest" ],
		  "server": [ "admin" ],
		  "player": [ "self", "admin" ],
		  "admin-server": [ "admin" ]
  	},
  	"home": {
  		"myprofile": [ "user" ],
		  "serverlist": [ "guest" ],
		  "serverdetails": [ "guest" ],
		  "online": [ "disabled", "admin" ],
		  "externalresources": [ "guest" ]
  	},
  	"server": {
	  	"players": [ "admin" ],
	  	"tribes": [ "admin" ],
	  	"wildcreatures": [ "admin" ],
	  	"wildcreatures-basestats": [ "admin" ],
	  	"wildcreatures-ids": [ "admin" ],
	  	"wildcreatures-statistics": [ "admin" ]
  	},
  	"player": {
		  "profile": [ "self", "admin" ],
		  "profile-detailed": [ "self", "admin" ],
		  "creatures": [ "self", "admin" ],
		  "creatures-basestats": [ "self", "admin" ],
		  "creatures-ids": [ "admin" ],
		  "creatures-cloud": [ "self", "admin" ],
		  "breeding": [ "self", "admin" ],
		  "crops": [ "self", "admin" ],
		  "generators": [ "self", "admin" ],
		  "kibbles-eggs": [ "self", "admin" ],
		  "tribelog": [ "self", "admin" ]
  	},
  	"admin-server": {
	  	"players": [ "admin" ],
	  	"tribes": [ "admin" ],
	  	"structures": [ "admin" ],
	  	"structures-rcon": [ "admin" ]
  	}
  },
  "disableDeveloperFetchSaveData": false,
  "backupsEnabled": false,
  "backupsDirectoryPath": "C:\\ARK Servers\\Backups",
  "discordBotEnabled": true,
  "webApiListenPrefix": "http://+:60001/",
  "webAppListenPrefix": "http://+:80/",
  "webAppRedirectListenPrefix": [
    "http://+:443/"
  ],
  "powershellFilePath": "C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe",
  "useCompatibilityChangeWatcher": true,
  "ssl": {
    "enabled":  false,
    "challengeListenPrefix": "http://+:80/",
    "name": "ark-bot-ssl",
    "password": "secret123",
    "email": "youremail@yourdomain.com",
    "domains": [
      "app.yourdomain.com"
    ],
    "ports": [ 80, 60001 ],
    "useCompatibilityNonSNIBindings":  true
  },
  "arkMultipliers": {
    "eggHatchSpeedMultiplier": 1.0,
    "babyMatureSpeedMultiplier": 1.0,
    "cuddleIntervalMultiplier": 1.0
  },
  "savegameExtractionMaxDegreeOfParallelism":  null,
  "servers": [
    {
      "key": "server1",
      "cluster": "cluster1",
      "saveFilePath": "C:\\ARK Servers\\server1\\ShooterGame\\Saved\\SavedArks\\TheIsland.ark",
      "displayAddress": "myarkserver.domain.com:27015",
      "ip": "127.0.0.1",
      "port": 27015,
      "rconPort": 27020,
      "rconPassword":  "password",
      "serverExecutablePath": "C:\\ARK Servers\\server1\\ShooterGame\\Binaries\\Win64\\ShooterGameServer.exe",
      "serverExecutableArguments":  "TheIsland?listen?Port=7777?QueryPort=27015?RCONPort=27020?RCONEnabled=True?SessionName=Server1?ServerPassword=?ServerAdminPassword=password?SpectatorPassword=password?MaxPlayers=5 -culture=en -nosteamclient -clusterid=cluster1 -ClusterDirOverride=\"C:\\ARK Servers\\cluster1\" -serverkey=server1",
      "steamCmdExecutablePath": "C:\\SteamCmd\\steamcmd.exe",
      "serverInstallDirPath": "C:\\ARK Servers\\server1",
      "usePowershellOutputRedirect": false,
      "disableChatNotificationOnGlobalCountdown": false
    },
    {
      "key": "server2",
      "cluster" :  "cluster1",
      "saveFilePath": "C:\\ARK Servers\\server2\\ShooterGame\\Saved\\SavedArks\\TheIsland.ark",
      "displayAddress": "myarkserver.domain.com:27016",
      "ip": "127.0.0.1",
      "port": 27016,
      "rconPort": 27021,
      "rconPassword":  "password",
      "serverExecutablePath": "C:\\ARK Servers\\server2\\ShooterGame\\Binaries\\Win64\\ShooterGameServer.exe",
      "serverExecutableArguments":  "TheIsland?listen?Port=7779?QueryPort=27016?RCONPort=27021?RCONEnabled=True?SessionName=Server2?ServerPassword=?ServerAdminPassword=password?SpectatorPassword=password?MaxPlayers=5 -culture=en -nosteamclient -clusterid=cluster1 -ClusterDirOverride=\"C:\\ARK Servers\\cluster1\" -serverkey=server2",
      "steamCmdExecutablePath": "C:\\SteamCmd\\steamcmd.exe",
      "serverInstallDirPath": "C:\\ARK Servers\\server2",
      "usePowershellOutputRedirect": false,
      "disableChatNotificationOnGlobalCountdown": false
    }
  ],
  "clusters": [
    {
      "key": "cluster1",
      "savePath": "C:\\ARK Servers\\cluster1"
    }
  ]
}
```

## Step 4: Port Forwarding

To access services remotely port forwarding has to be configured in your router and/or other firewalls.

For more information, see [Port Forwarding](https://github.com/tsebring/ArkBot/wiki/Port-Forwarding).

## Step 5: Discord Bot

Getting your Discord bot up and running is easy.

* Register and create your Discord application on https://discordapp.com/developers.
* Create a bot user for your newly created application by clicking "Create a bot user".
* Copy **App Bot User Token** to the `botToken` setting in your config.
* To join the bot to your server you have to replace `YOUR_CLIENT_ID_HERE` in the link below with the **Client ID** from your Discord application and open the link in your browser.

```
https://discordapp.com/oauth2/authorize?&client_id=YOUR_CLIENT_ID_HERE&scope=bot&permissions=0
```

Step-by-step instructions with screenshots can be found using Google [Discord adding your bot to your server](https://www.google.com/search?q=discord+adding+your+bot+to+your+server).

## Step 6: HTTPS (SSL)

Enabling SSL (HTTPS) is important to protect users against [session hijacking](https://en.wikipedia.org/wiki/Session_hijacking). With SSL enabled the bot will attempt to issue a free SSL-certificate using [Lets Encrypt](https://letsencrypt.org/). Once the SSL-certificate has been issued, it is valid for 90 days, after which it must be renewed.

For the SSL-certificate to be issued you need to prove that you control the domain name; the domain must be pointed to your public IP and port `80` must be open externally and available for the bot to bind locally.

Any errors during the process will appear in the ARK Bot console and in the log files. If the process is successful, the bot will continue booting up like normal.

### Minimal configuration

Edit your configuration according to the SSL template. In the template change the settings outlined below:

| Key | Description |
|---|---|
| `password` | A secure password to protect your SSL-certificate. |
| `email` | Email address to use when registering with Lets Encrypt. Will receive notifications when issued SSL-certificates are about to expire. |
| `domains` | Domain name(s) to issue the certificate for. |

You may use `useCompatibilityNonSNIBindings` `false` if your OS supports SNI bindings (IIS8/Windows Server 2012, Windows 8 etc).

The bot requires [netsh](https://technet.microsoft.com/en-us/library/bb490939.aspx) to configure these bindings.

### SSL template
```json
  "webAppListenPrefix": "https://+:443/",
  "webApiListenPrefix": "https://+:60001/",
  "webAppRedirectListenPrefix": [
    "http://+:80/"
  ],
  "ssl": {
    "enabled":  true,
    "challengeListenPrefix": "http://+:80/",
    "name": "ark-bot-ssl",
    "password": "secret123",
    "email": "youremail@yourdomain.com",
    "domains": [
      "app.yourdomain.com"
    ],
    "ports": [ 443, 60001 ],
    "useCompatibilityNonSNIBindings":  true
  },
```