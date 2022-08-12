## Create bot in **Discord Developer**
Firstly you will need an **discord account**, then go to [Discord Developer Page](https://discord.com/developers/applications) and in **application** go to **new application**.
<img src="https://user-images.githubusercontent.com/107474038/181914394-4f21c216-7c17-45bb-80cd-029b834313b9.png" alt="drawing" width="1000"/>

In there you can change **Name**, **Avatar**, **Description** and **Status** after that you can go to **bot section** and **create a new bot**.
<img src="https://user-images.githubusercontent.com/107474038/181914413-7a2e1349-7d55-4fbe-b4d1-8f2a0f77db24.png" alt="drawing" width="1000"/>

Here you need to **reset token** and **copy it** (**Don't give this token to anyone**) then scroll down to **Message content intent** and check it<br>
<img src="https://user-images.githubusercontent.com/107474038/184443639-f6dc6dbc-25bc-4f0c-a6a9-61997e8740b7.png" alt="drawing" width="1000"/>
<br>
and now that your bot is created last thing to do is to add it to your server, go to **OAuth2** -> **URL Generator** and for **scope** select **bot** and for **permissions** select **administrator** and you will be granted a **link** for **adding the bot to your server**.
<img src="https://user-images.githubusercontent.com/107474038/181914429-8dc17ba1-bb3f-4c8a-b590-38b465e9f124.png" alt="drawing" width="1000"/>
<img src="https://user-images.githubusercontent.com/107474038/181914431-58003a82-28ef-4060-86be-92c947e97ad7.png" alt="drawing" width="1000"/>
<img src="https://user-images.githubusercontent.com/107474038/181914435-f81156ef-01a9-4aeb-bcca-15cd4377d02c.png" alt="drawing" width="1000"/>

## How to host your bot
To host your bot you will need a **server**, i recommend using a **vps** because they are **cheap** and will do the job just fine, you should choose some **vps** with **high internet speed** i tried **[contabo](https://contabo.com/en/)** and it didn't work so well with **200mb/s** and some stutters now and then. Now i am using **free orancle vps** that has **1 gb/s** and i will show you how to **host bot** on that (***you can still follow if you want to do this on any other platform***). 
### Create orancle account and get you free vps (credit card required just to sign in)
First you should sign up in **[Orancle cloud](https://www.oracle.com/cloud/sign-in.html)**. After that you should be on a main page, scroll down to the section called **Launch Resources** and go in to **Create a VM instance*
<img src="https://user-images.githubusercontent.com/107474038/181945037-9b4e38f0-74c7-45b2-a3d7-0ffe84bb7810.png" alt="drawing" width="1000"/><br>
Give it a name you want and tweak the settings to your liking but the most important part is that you scroll down to **Image and Shape** and click **edit** in here i will change the **image** to **Ubuntu 20.04** and what you need to do is change shape to **Ampere** select **VM.Standard** and select **1 OCPU** and **1 GB of ram** (**Because server will not need more and if you want to add more first read [how free instances work](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm)**)
<img src="https://user-images.githubusercontent.com/107474038/181953896-c43b9e01-cc95-47f1-afb0-18f2c93a6231.png" alt="drawing" width="1000"/><br>
After that scroll down and **download ssh public** and **private key** for logging in your machine after that go to create and wait for it to go online.
After that copy the global ip adress and username then go to your **terminal** or **powershell** and type in this command and change following:<br>
`ssh -i 'LOCATION_OF_YOUR_PRIVATE_KET_CHANGE_ME' 'USERNAME_CHANGE_ME'@'GLOBAL_IP_CHANGE_ME'`<br>
*also if you are on linux you need to change permission for private.key to 600 with following command:*<br>`chmod 600 'LOCATION_OF_THE_PRIVATE_KEY_CHANGE_ME'`<br>
and with this you will gain access to your **VM machine terminal**.<br> *you can also get access to the VM through orancle clound console*
### Setup bot on your machine
To setup this bot on your machine you will need to run following commands in order: <br>
`sudo apt-get update && sudo apt-get upgrade -y && sudo apt-get install git curl -y && curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash - && sudo apt-get install -y nodejs`
<br>
`git clone https://github.com/itzpere/lisamp.git`
<br>
`cd lisamp`
<br>
`npm install`
<br>
`sudo npm i pm2 -g`
<br>
`nano config.json`
<br>
in here you paste in following code and change token for your token, after you are done press ctrl+x  ->  y  -> enter <br>
```json
{
   "token"   : "YourBotToken"
}
```
and lastly
<br>
`pm2 start index.js`
<br><br>
And after all that your bot is up and running forever, if you want to update your bot to the newer version of this code type in this commands:<br>
`pm2 stop index.js`
<br>
`git reset --hard HEAD`
<br>
`git pull`
<br>
`pm2 start index.js`
<br>
And that is it your only bot that will not lag or stutter, now if you want to configure this bot more see how this bot works and the docs