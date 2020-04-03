# CLI Command extractTranslations

### Command
```powershell
hso-d365 extractTranslations
hso-d365 extract
```

### Configuration
You project crm.json file contains a setting for translation:
1. resx (default)

This one is recommended since it uses [Xrm.Utility.getResourceString](https://docs.microsoft.com/en-us/powerapps/developer/model-driven-apps/clientapi/reference/xrm-utility/getresourcestring) under the hood. 
When running the extractTranslations command a src/translation/locales/locales.resx file will be generated if not there.
Please duplicate and rename for each required language to filenames like locales.1033.resx. When running the extractTranslations command again, all resx file keys will be updated.

2. i18n

The created project contains a i18next-scanner.config.js file for specifying required translations. When running the extractTranslation command a src/translation/locales/{LCID}.json file will be generated for every language.
See [i18next-scanner](https://github.com/i18next/i18next-scanner) for more information about i18n.

### Description
CLI Command 'extractTranslations' extracts all translation from project TypeScript files.
The TypeScript files using translations, needs to specify all translation files as [dependencies](https://docs.microsoft.com/en-us/dynamics365/customerengagement/on-premises/developer/web-resource-dependencies). The [Deploy command](CommandDeploy) will do this job for you.

### Help
Use command
```powershell
hso-d365 extractTranslations --help
```

### Examples
```powershell
hso-d365 extract
```