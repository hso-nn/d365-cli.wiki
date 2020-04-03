# CLI Command extractTranslations

### Command
```powershell
hso-d365 extractTranslations
hso-d365 extract
```

### Configuration
You project crm.json file contains a setting for translation:
1. resx (default)

A file src/translations/locales/locales.resx will be generated/updated.
Please duplicate and rename for each required language to filenames like locales.1033.resx. When running the extractTranslations command again, all resx file keys will be updated.

2. i18n

The created project contains a i18next-scanner.config.js file for specifying required translations. When running the extractTranslation command a src/translation/locales/{LCID}.json file will be generated for every language.
See [i18next-scanner](https://github.com/i18next/i18next-scanner) for more information about i18n.

### Description
CLI Command 'extractTranslations' extracts all translation from project TypeScript files.

### Help
Use command
```powershell
hso-d365 extractTranslations --help
```

### Examples
```powershell
hso-d365 extract
```