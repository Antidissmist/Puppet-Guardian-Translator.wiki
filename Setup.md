## 1. Get Tampermonkey
Get the [Tampermonkey](https://www.tampermonkey.net/) browser extension. Tampermonkey is an extension that allows you to run custom scripts on certain websites. This one only runs on the Puppet Guardian website to replace text.
## 2. Install the script
- Find the Tampermonkey logo on your extension bar, and open up its little menu.
- Go to the Dashboard.
<img width="150" alt="dash" src="https://github.com/user-attachments/assets/e61c7fac-fc39-4a40-80b5-91d9475aaf53" />

- Open the tab labeled "Utilities".
<img width="550" alt="utils" src="https://github.com/user-attachments/assets/1367d3be-def7-4a7e-83ac-4b53469f16f4" />


- Find "Import from URL", and paste in the script's url: 

```
https://raw.githubusercontent.com/Antidissmist/Puppet-Guardian-Translator/refs/heads/main/userscript.js
```

<img width="500" alt="importurl" src="https://github.com/user-attachments/assets/f6f3bff0-c543-4b96-97e5-7a7b4f2dcbec" />


- Click Install.
- Confirm it's installed, by checking "Installed Userscripts" to see "Puppet Guardian Translator", and the green toggle is Enabled.
<img width="600" alt="yippee" src="https://github.com/user-attachments/assets/90a4f179-2308-49da-9368-79006d2b7ac9" />



## 3. The annoying part
This script uses the Google Translate API to live translate text. If you want to live translate text, you'll have to use Google Cloud to get yourself an API key. This does require you to setup billing, but the amount of text that needs to be translated is really small, and it hasn't costed me a cent so far.

⭐You can totally use the script and play the game now without this feature, because plenty of text is pre-translated and stored in this repository. However chat messages, usernames, probably most quest dialogs, etc. will not be translated. 

"But wait, doesn't my browser have a built in 'translate this page' feature"? That's true, and I could make the script use that as a backup, but the translations were kind of worse than Google Translate.

### Setting up Google Cloud Translation

Here is Google's guide on setting up the Cloud Translation API: 
https://cloud.google.com/translate/docs/setup 
We just want the basic "v2" edition.

Here is what you need to do, following along that guide, until "Enabling the API":

### 1. Create a new Google Cloud project

### 2. Enable billing

Google Cloud allows you to setup a Budget to alert you if it starts to charge you money:
- https://cloud.google.com/billing/docs/how-to/budgets#add-new-budget
- https://console.cloud.google.com/billing/budgets

### 3​. Enable the Cloud Translation API

### 4. Get your API key:
- Navigate to the [Google Cloud Console](https://console.cloud.google.com) for your new project.
- Now in the top left menu, go to `APIs & Services > Enabled APIs & Services`.
- On the left bar, click on the `Credentials` tab.
- On the top, click `+ Create Credentials`, and `API key`.
- In the popup menu, click `Restrict key`, and search for the `Cloud Translation API`.
- Click `Create`.
- The window will now show you your API key that you can copy. You can also click the key's name in the list, and "Show Key".
- When you start the game, you will notice a tiny gear icon in the top left. In this menu you can paste in your API Key for the script to use, and it should be good to go!
<img width="200" alt="api enter" src="https://github.com/user-attachments/assets/f1a0ec7e-312b-4563-8314-9f8f37078aea" />

