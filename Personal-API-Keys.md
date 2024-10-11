## API Key Creation

This page outlines how to create your own set of API keys for use with the YouTube add-on.

1. Sign in at https://console.developers.google.com/
2. Create a project if not exists.
3. Search for "APIs and Services" in the top, middle seach bar.
4. Activate the "Youtube data API v3"
    - Click in the left menue at "**Library**" and us the search bar to search for "**Youtube**".
    - Select the "**Youtube data API v3**" API and click at the "enable" button.
5. Create a API key
    - In the left menue click at "**Credentials**" then "**+ Create Credentials**" and select "**API key**".
      Your new key appear in the "**API keys**" section. 
    - At the right side choose the three dots for "Actions" and choose "**Edit API key**".
    - In section "**API restrictions**" select "**Restrict key**" and choose the "**Youtube data API v3**" API, press "**SAVE**"
6. Create a OAuth Client ID
    - In the left menue click at "**Credentials**" then "**+ Create Credentials**" and select "**OAuth client ID**"
    - for "**Applicatoin type**" select "**TVs and limited input devices**"
    - for "name", name it like you want!
7. Setup a "OAuth consent screen"
    - It could be possible that this is autmatically done during the cration of the OAuth Client ID, if not ...
    - In the left menue click at "**OAuth consent screen**" and create a new one.
    - Fill out the form, all fields with an \* are mandatory. In general you can add dummy values.
    - It is **important** to activete this consent screen. For this click at the "**PUBLISH APP**" button and confirm the dialog window.

## Configure the Add-on

The final step is to add your keys to the YouTube add-on, this can be done using one of the following methods.

##### Method 1
Configure the add-on:
- `Settings -> API -> API Key` = API KEY HERE
- `Settings -> API -> API Id` = CLIENT ID HERE
- `Settings -> API -> API Secret` = CLIENT SECRET HERE

##### Method 2
Configure the add-on:
- `Settings -> API -> API Key` = BLANK/EMPTY
- `Settings -> API -> API Id` = BLANK/EMPTY
- `Settings -> API -> API Secret` = BLANK/EMPTY

Enable the api configuration page, to enable this go to the `Settings - API` and enable `Enable API configuration page`<br/><br/>
You should then be able to update your keys by visiting `http://<IP of Kodi device>:<port>/youtube/api`<br/>
The port used is `Settings - HTTP Server - Port` which by default is `50152`<br/><br/>
You can bookmark the results page for quick updates in the future. Be sure to disable this feature after use.

##### Method 3
Configure the add-on:
- `Settings -> API -> API Key` = BLANK/EMPTY
- `Settings -> API -> API Id` = BLANK/EMPTY
- `Settings -> API -> API Secret` = BLANK/EMPTY

Shutdown Kodi

Manually edit [userdata](https://kodi.wiki/view/Userdata)/addon_data/plugin.video.youtube/api_keys.json<br />
**Note:** With this method you'll need to remove `.apps.googleusercontent.com` from your Client ID

```
{
    "keys": {
        "developer": {}, 
        "personal": {
            "api_key": "API KEY HERE", 
            "client_id": "CLIENT ID HERE", 
            "client_secret": "CLIENT SECRET HERE"
        }
    }
}
```

## Restart Kodi

## Sign In

During the add-on Sign in process you'll be asked to `Connect a device` twice.

The second time you `Connect a device`, you will be prompted with:
```
This app isn't verified
This app hasn't been verified by Google yet. Only proceed if you know and trust the developer.
```

From there clicking `Advanced` and `Go to <your project name> (unsafe)` allows you to complete the process.

**Note:** <br/>
If you are unable to complete this, you may also need to enable "Less secure app access" which is disabled by default. <br/>
Once logged into your Google account, visit https://myaccount.google.com/lesssecureapps
