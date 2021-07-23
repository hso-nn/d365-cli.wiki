# Installation

### Command
```
npm install -g @hso/d365-cli
```

### Prerequisites
* Install [Node](https://nodejs.org/en/). [Read more](#node)
* Install [ESlint plugin](#eslint) for you IDE

#### <a name="node"></a>Node
Please have [Node](https://nodejs.org/en/) installed. The projects will use the [Node Package Manager](https://www.npmjs.com/) to install JavaScript/TypeScript packages

#### <a name="eslint"></a>ESLint
When using [Visual Studio Code](https://code.visualstudio.com/download) as IDE
    * Have Visual Studio Code [ESLint plugin](https://github.com/microsoft/vscode-eslint) installed. The projects have an [ESLint Configuration](https://eslint.org/docs/user-guide/configuring/#configuring-eslint) to lint/validate the code build and compile time. The [ESLint plugin](https://github.com/microsoft/vscode-eslint) is for build time
    * In Visual Studio Code extensions list right-click ESLint extension and click 'Extension Settings'
    * Scroll down in the settings and look for 'Eslint: <b>Probe</b>'
    * Make sure it has following items:
        * javascript
        * javascriptreact
        * typescript
        * typescriptreact    


    * If you can not find the 'Eslint: <b>Probe</b>' setting, use 'Edit in settings.json' and add following configuration:
     ```json
     "eslint.validate":[
         "javascript",
         "javascriptreact",
         "typescript",
         "typescriptreact"
     ],
     ```
     
Recommended for debugging: [Fiddler](https://www.telerik.com/fiddler/fiddler-classic). See also [Debugging](Debugging)