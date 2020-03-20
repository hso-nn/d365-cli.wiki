# CLI Command setFormCustomizable

### Command
```powershell
hso-d365 setFormCustomizable <customizable>
```

### Description
CLI Command 'setFormCustomizable' sets the solution forms iscustomizable/canbedeleted true/false. When preparing a solution to be exported managed, it's recommended to 'lock' the webresources to prevent customer hackings/discussions.

### Help
Use command
```powershell
hso-d365 setFormCustomizable --help
```

### Examples
```powershell
hso-d365 setFormCustomizable false
```