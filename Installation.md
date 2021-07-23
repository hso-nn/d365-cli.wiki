# Installation

### Command
```
npm install -g @hso/d365-cli
```

### Prerequisites
* Please install [Node](https://nodejs.org/en/). The cli and generated projects will use the [Node Package Manager](https://www.npmjs.com/)
* When using [Visual Studio Code](https://code.visualstudio.com/download) as IDE
    * Please have Visual Studio Code [ESLint plugin](https://github.com/microsoft/vscode-eslint) installed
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