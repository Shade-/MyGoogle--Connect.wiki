## Requirements

* MyBB, of course. MyGoogle+ Connect works only with 1.6.x and 1.8.x MyBB installations.
* [PluginLibrary][3], a set of useful functions for MyBB which lets MyGoogle+ Connect be installed on your board
* [cURL](http://en.wikipedia.org/wiki/CURL) operating on your server
* 10 minutes of your time

## 1. Set up the Google+ Application

First of all you need to create a Google+ application with some basic configuration options filled in.

### 1. Create the app

Open [this link][1] and click on **Create project**.

![](http://i.imgur.com/dDGmv8E.png)

You will be asked to confirm your account through either a phone call or a SMS if you haven't done it yet. Fill the popup with your project's name (can be anything) and with a unique string which works as an identifier (can be anything too).

### 2. Create API Key

Now it's time to edit some funny stuff. Under the **APIs & auth** group, open the **Credentials** panel.

![](http://i.imgur.com/DlUx7KE.png)

Click on **Create new key** in the **Public access API** section, the one placed at the very bottom of the screen.

![](http://i.imgur.com/o7T2uGG.png)

You will be asked to pick up a flow. Choose **Server key**.

![](http://i.imgur.com/C9rb7VK.png)

Skip the following "allowed IPs" step. You don't really need anything in that field, so when you see it, just click on **Create**, like in the following picture.

![](http://i.imgur.com/cM210Ts.png)

### 3. Create a client ID

Now that you have set up a API Key, you must set up a client ID as well. In the same **Credentials** panel, scroll up until you find the **OAuth** section and click on **Create new client ID**.

![](http://i.imgur.com/dxJwbFv.png)

A popup will appear asking you a couple of things.

![](http://i.imgur.com/6mqcCsE.png)

Everything is explained below.

#### Application type
This must be set to **Web Application**.

#### Authorized Javascript origins
This must be filled with your fully qualified domain name (eg.: http://www.example.com). Note that https **is not required**

#### Authorized redirect URI
This should be filled with a list of URLs separated each by a newline with the allowed URLs that Google will redirect to when any user will authenticate your application. This is used to prevent data tampering and it's a fairly safe security measure.

MyGoogle+ Connect may redirect to 3 different and unique URLs. So, you must add them all. Provided that your fully qualified domain name is http://www.example.com, you will need to add to this field:
- http://www.example.com/mygpconnect.php?action=do_login
- http://www.example.com/usercp.php?action=do_gplink
- http://www.example.com/usercp.php?action=mygpconnect

Adapt them to your real domain name, and save.

### 4. Activate Google+ API

Go in the **APIs & auth** panel, **APIs** section.

![](http://i.imgur.com/azbEeS0.png)

Disable everything by clicking once on every "on" switcher. Once you have all set to "off", enable **Google+ API**. You should have something like this:

![](http://i.imgur.com/vZXN8gy.png)

## 2. Upload files

Download all the files provided either on GitHub or on the official Mods Site package and **upload them to your MyBB root**. This is likely the place where all the main files and folders are located (eg.: /, /forum, /board, /forums, etc.). All of them are required for the plugin to work, so be sure to upload them keeping the same structure they are ordered in the package. Every file must be placed inside the correct folder for the plugin in order to work.

## 3. Install the plugin

Open your Admin Control Panel and, within the Plugins section, **Install & Activate** MyGoogle+ Connect. An attempt to edit header_welcomeblock_guest template will be made in order to add the login button. Modified themes **may not be modified** by the search and replace routines.

## 4. Configure the plugin

As you may now notice, if you try to login clicking the button in your Forum's header the following message will appear:

![](http://f.cl.ly/items/0p0A1X1D0f3K2i2s071L/Schermata%2004-2456400%20alle%2018.33.01.png)

This means you haven't configured the client ID, the client secret or the API Key of your Google+ application. They are long alphanumeric strings which are required for the plugin to exchange data between your board and your Google+ application.

Open [Google+ Developers][1], open your application and open the **Credentials** pane. Pick up the Client ID, the Client Secret and the API Key you have created in the steps above.

![](http://i.imgur.com/uhmZr1E.png)

You will need to paste them into MyGoogle+ Connect settings placed into your Admin Control Panel settings pane, and you've done. Now you can use MyGoogle+ Connect to login and register through Google+!

[1]: https://cloud.google.com/console/project
[3]: https://github.com/frostschutz/PluginLibrary