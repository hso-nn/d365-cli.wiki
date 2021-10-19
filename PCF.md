# BETA VERSION
### Be aware that this is a beta version. All PCF documentation is bundled here for now and will be rearranged when out of beta version.

# PCF [PowerApps Component Framework](https://docs.microsoft.com/en-us/powerapps/developer/component-framework/overview)

### Prerequisites
* Install [Microsoft Power Platform CLI](https://docs.microsoft.com/en-us/powerapps/developer/component-framework/get-powerapps-cli)
* Install beta version of @hso/d365-cli (npm install -g @hso/d365-cli@beta)
* Read [PowerApps CLI documentation](https://docs.microsoft.com/en-us/powerapps/developer/component-framework/import-custom-controls)

### Background information
The @hso/d365-cli wraps the PowerApps CLI (PAC). There are several reasons for that:
* Several PAC commands will be automated by @hso/d365-cli
* The default PAC component is not a React template, but @hso/d365-cli will create a React template
* Documentation in PAC how to setup a Solution is not very clear, but @hso/d365-cli will do the setup
* @hso/d365-cli will not do the deployment, since it needs private Microsoft entities, which may change in future
* @hso/d365-cli is 100% compatible with PowerApps CLI. It only helps you

### Create your first component
* It's recommended to create a separate solution in Dataverse first
* [Create](https://github.com/hso-nn/d365-cli/wiki/CommandNew) a project as before. Now instead of only a Webresources map it will create a PCF map as well. It will also ask some extra questions
* Fill missing values in Solution/src/Other/Solution.xml
* Navigate to the PCF map and create a component: hso-d365 new LinearComponent
* Navigate to LinearComponent folder and build: npm run build
* Navigate to PCF/Solutions folder and build: hso-d365 build
* Solutions/bin folder contains import packages for Dataverse

### Debugging
* Browse to PCF map and use command: hso-d365 showFiddlerRule

### Deploy
The PAC way of deployment is using the solution package. It's possible during development to deploy a component.
For that you can use: hso-d365 deploy.

You need to setup an [environment connection](https://docs.microsoft.com/en-us/powerapps/developer/component-framework/import-custom-controls#connecting-to-your-environment)
