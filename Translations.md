# Translations

## Resources
When a project is created it contains resources for translations:
1. i18next-scanner-config.js
2. src/translation/Translation.ts
3. Command/script for extraction

## Extraction
Running the [extractTranslations command](CommandExtractTranslations) or running
```powershell 
npm run extractTranslations
```
will extract translations from all Translation.translate invocations and puts them in src/translation/locales folder.

## Example
```typescript
import {Translation} from '../translation/Translation';

export class EntityForm {
    static async onLoad(executionContext: Xrm.Events.EventContext): Promise<void> {
        console.log(Translation.translate('this will be translated');
    }
}
```