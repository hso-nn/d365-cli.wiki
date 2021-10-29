# Installation

### Command
```
npm install -g @hso/d365-cli
```

### Prerequisites
* Install [Node](https://nodejs.org/en/). Select the LTS Version (Long Term Support). [Read more](#node)
* Install [Python](https://www.python.org/)
* Install [ESLint plugin](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint). [Read more](#eslint)
* Install [Fiddler](https://www.telerik.com/fiddler/fiddler-classic). [Read more](#fiddler)
* [Configure Visual Studio Code](#visualstudiocode)
* [Configure Application Registration](#appregistration)

#### <a name="node"></a>Node
[Node](https://nodejs.org/en/) is the [Node Package Manager](https://www.npmjs.com/) used by the projects to install JavaScript/TypeScript packages

#### <a name="python"></a>Python
Python is used by nodes-sass. Install can be done via choco, Visual Studio Installer, etc.
```PowerShell
choco install fiddler
```

#### <a name="eslint"></a>ESLint
When using [Visual Studio Code](https://code.visualstudio.com/download) as IDE, have Visual Studio Code [ESLint plugin](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) installed. The projects have an [ESLint Configuration](https://eslint.org/docs/user-guide/configuring/#configuring-eslint) to lint/validate the code build and compile time. The [ESLint plugin](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) is for build time.

#### <a name="fiddler"></a>Fiddler
[Fiddler Classic](https://www.telerik.com/fiddler/fiddler-classic) is recommended for debugging. It is a proxy and will serve local files instead of server files. Fiddler needs some settings in general and rules for every project. See [Debugging](Debugging) for adding rules.

Installing Fiddler Classic may be hard, since you need to pass some registration. To easy this, you can use [Chocolately](https://chocolatey.org/).
```PowerShell
choco install fiddler
```

Fiddler settings:
* Start Fiddler and click 'Tools' and 'Options...'
* Click 'HTTPS' tab
    * Select 'Capture HTTPS CONNECTs', 'Decrypt HTTPS traffic', 'Ignore server certificate errors (unsafe)
    * Select '...from browsers only' in dropdown
    * In 'Skip descryption for the following hosts:' add
        *.microsoft.com;
        *.microsoftonline.com;
        *.live.com;
        *.office.net;
    * ![FiddlerHttps](https://user-images.githubusercontent.com/10650072/136516175-7b3da923-8be6-49d0-9678-ac87775dc583.PNG)

* Click 'Connections' tab
    * Select 'Reuse client connections', 'Reuse server connections', 'Act as system proxy on startup', 'Monitor all connections', 'DefaultLAN'
    * In 'Bypass Fiddler for URLs that start with:' add
        <-loopback>;
        *office.net;
        *office365.com;
        *live.com;
        *.microsoft.com;
        *.microsoftonline.com;
    * ![FiddlerConnections](https://user-images.githubusercontent.com/10650072/136516178-402cd6b7-82a6-4e21-9b56-1f3d1f52a791.PNG)

#### <a name="visualstudiocode"></a>Configure Visual Studio Code
Running the CLI commands in Visual Studio Code will give an error, since PowerShell by default restricts running scripts unless the execution policy is changed. This can be done by following steps:
1. Open Visual Studio Code
2. Press ctrl + shift + p)
3. Type "settings.json" and select option 'Preferences: Open Settings (JSON)' to edit the settings.json
4. Add following part inside the brackets
```JSON
"terminal.integrated.profiles.windows": {
  "PowerShell": {
    "source": "PowerShell",
    "icon": "terminal-powershell",
    "args": ["-ExecutionPolicy", "Bypass"]
  }
},
"terminal.integrated.defaultProfile.windows": "PowerShell",
```
Make sure you make this change in the Global and not in your own workspace.

#### <a name="appregistration"></a>Configure Application Registration
By default the project uses an [Application Registration](https://docs.microsoft.com/en-us/azure/active-directory/develop/quickstart-register-app) provided by [HSO](https://hso.com), which is multi-tenant and will be fine for most projects.
If an IT department does not allow that, they have to create an Application Registration in their own tenant and the project needs the clientId and Redirect url:
1. In Azure Active Directory create an [Application Registration](https://docs.microsoft.com/en-us/azure/active-directory/develop/quickstart-register-app)
2. In API Permissions assign Dynamics CRM (user_imporsonate)
3. In Authentication switch on both 'Access tokens (used for implicit flows)' and 'ID tokens (used for implicit and hybrid flows)'
4. Set Redirect url equal to the project tools/crm.json/adal/redirectUri
5. Copy client Id and put in the project tools/crm.json (adal/clientId)
