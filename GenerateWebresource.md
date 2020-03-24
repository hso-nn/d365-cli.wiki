# CLI Command generate Webresource [name]

### Command
```powershell
hso-d365 generate Webresource [name]
```

### Description
CLI Command 'generate Webresource [name]' generates a Webresource. Via a prompt a template can be choosen:
* HTML
* React

An entry will be added for the webpack.config.js file.

### Generated files
Following files will be generated:
1. src/[name]/[name].html
2. src/[name]/[name].scss
3. src/[name]/[name].ts

### HTML template [name].ts
This is the root file. The onLoad function is the starting point for the code. The Xrm.GlobalContext is passed as parameter.

```typescript
import './[name].scss';

class [name] {
    public static onLoad(globalContext: Xrm.GlobalContext): void {
        // code here
    }
}

export function onLoad(): void {
    const globalContext = Xrm.Utility.getGlobalContext();
    Webresource.onLoad(globalContext);
}
```

### React template [name].ts using [State hook](https://reactjs.org/docs/hooks-state.html)
```typescript
import ReactDom from 'react-dom';
import './[name].scss';
import {Translation} from '../translation/Translation';

// eslint-disable-next-line @typescript-eslint/no-empty-interface
interface [name]Props {}

// eslint-disable-next-line no-unused-vars,max-lines-per-function
const [name]: React.FC<WebresourceProps> = (props: [name]Props): JSX.Element => {
    const [translationInitialized, setTranslationInitialized] = useState(false);
    Translation.init({
        relativePath: '<%= publisher %>_/<%= namespace %>/locales'
    }).then(() => {
        setTranslationInitialized(true);
    });

    // eslint-disable-next-line max-lines-per-function
    return (
        <>
            {translationInitialized && <span>{Translation.translate('Language')}</span>}
        </>
    );
};
export default [name];

export function onLoad(): void {
    const rootDiv = document.getElementById('[name]');
    ReactDom.render(<[name]/>, rootDiv);
}
```

### Help
Use command
```powershell
hso-d365 generate Webresource --help
```
