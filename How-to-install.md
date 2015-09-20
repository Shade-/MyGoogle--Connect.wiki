## Requirements

* MyBB, of course. MyGoogle+ Connect works only with 1.6.x and 1.8.x MyBB installations.
* [PluginLibrary][3], a set of useful functions for MyBB which lets MyGoogle+ Connect be installed on your board
* [cURL](http://en.wikipedia.org/wiki/CURL) operating on your server
* 10 minutes of your time

## 1. Set up the Google+ Application

First of all you need to create a Google+ application with some basic configuration options filled in.

### 1. Create the app

Open [this link](https://console.developers.google.com/project) and click on **Create project**.

![](http://i.imgur.com/ITWA4e9.png)

You will be asked to confirm your account through either a phone call or a SMS if you haven't done it yet. Fill the popup with your project's name (can be anything).

![](http://i.imgur.com/2VavPxN.png)

### 2. Create API key

Now it's time to edit some funny stuff. Under the **APIs & auth** group, open the **Credentials** panel.

![](http://i.imgur.com/ZQS30NZ.png)

Click on **Add credentials** and select the **API key** option, which should be the first one in the dropdown.

![](http://i.imgur.com/UA9xyVV.png)

You will be asked to pick up a flow. Choose **Server key**.

![](http://i.imgur.com/lYNZE6x.png)

Choose a name (can be anything) and skip the following "allowed IPs" step. You don't really need anything in that field, so when you see it, just click on **Create**, like in the following picture.

![](http://i.imgur.com/J1yKCEu.png)

Now you should have an API key.

![](http://i.imgur.com/QvwsrcA.png)

### 3. Create a client ID

In the same **Credentials** panel, click once again on **Add credentials** and select the second option in the dropdown menu (**OAuth 2.0 client ID**).

![](http://i.imgur.com/J4sEc0h.png)

If you haven't set up a project name for the consent screen, you will be asked to do so before attempting to create a client ID. Follow the instructions on screen until you are allowed to create the client ID.

![](http://i.imgur.com/ucuYP38.png)

A popup will appear asking you a couple of things.

![](http://i.imgur.com/YRMPhPX.png)

Everything is explained below.

#### Application type
This must be set to **Web Application**.

#### Authorized Javascript origins
This must be filled with your fully qualified domain name (eg.: http://www.example.com). Note that https **is not required**.

#### Authorized redirect URI
This should be filled with a list of URLs separated each by a newline with the allowed URLs that Google will redirect to when any user will authenticate your application. This is used to prevent data tampering and it's a fairly safe security measure.

MyGoogle+ Connect may redirect to 3 different and unique URLs. So, you must add them all. Provided that your fully qualified domain name is http://www.example.com, you will need to add to this field:
- http://www.example.com/mygpconnect.php?action=do_login
- http://www.example.com/usercp.php?action=do_gplink
- http://www.example.com/usercp.php?action=mygpconnect

Adapt them to your real domain name, and save. **Note that the URLs must match precisely: just one mismatched character and you will encounter a mismatch_redirect_uri error when trying to log in**. www **does** matter, so if your site is using the www prefix you must include it as well.

Now you should have the client ID and a secret ID.

![](http://i.imgur.com/3JWdSiT.png)

Please note that all the confidential informations shared on this page have been deleted for security measures and they are no longer active.

### 4. Activate Google+ API

Open the **APIs & auth** panel and go to the **APIs** section.

![](http://i.imgur.com/ZQS30NZ.png)

Search **plus** in the search field.

![](http://i.imgur.com/CUMePtD.png)

Open **Google+ API** and click on **Enable**.

![](http://i.imgur.com/796nw6f.png)

You can disable the other by-default-enabled APIs.

## 2. Upload files

Download all the files provided either on GitHub or on the official Mods Site package and **upload them to your MyBB root folder**. This is likely the place where all the main files and folders are located (eg.: /, /forum, /board, /forums, etc.). All of them are required for the plugin to work, so be sure to upload them keeping the same structure they are ordered in the package. Every file must be placed inside the correct folder if you want the plugin to work properly.

## 3. Install the plugin

Open your Admin Control Panel and, within the Plugins section, **Install & Activate** MyGoogle+ Connect. An attempt to edit header_welcomeblock_guest template will be made in order to add the login button. Custom themes **may not be modified** by the search and replace routines: if that's the case, you should add the button yourself.

## 4. Configure the plugin

As you may notice, if you try to login clicking the button in your Forum's header the following message will appear:

![](http://f.cl.ly/items/0p0A1X1D0f3K2i2s071L/Schermata%2004-2456400%20alle%2018.33.01.png)

This means you haven't configured the client ID, the client secret or the API Key of your Google+ application. They are long alphanumeric strings which are required for the plugin to exchange data between your board and your Google+ application.

Open Google+ Developers, open your application and open the **Credentials** pane. Pick up the Client ID, the Client Secret and the API Key you have created in the steps above.

![](http://i.imgur.com/uhmZr1E.png)

Paste them into MyGoogle+ Connect settings placed into your Admin Control Panel settings pane, and you're done. Now you can use MyGoogle+ Connect to login and register through Google+!

[3]: https://github.com/frostschutz/PluginLibrary