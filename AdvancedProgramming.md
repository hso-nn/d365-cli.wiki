# Advanced Programming

Since it is very hard to upload the javascript files after every change, it is easier to do some advanced programming. There are several ways to implement, but a good one is using [Fiddler AutoResponder](https://docs.telerik.com/fiddler/knowledgebase/autoresponder).

You need the to be debugged webresource once to the D365 environment. Once the file is deployed, it is possible to point to a local file instead of the D365 environment file:
  * Start fiddler
  * Select AutoResponder (right side)
  * Check 'Enable rules'
  * Click 'Add Rule'
  * In Rule Editor (bottom) enter following lines (replace <publisher>, <namespace> by values entered during creating project. Also fix first part of the path C:\git\myFirstProject):
    * REGEX:(?insx).+\\/yourpublisher_\\/yournamespace\\/(?'foldername'[^?]*)\\/(?'fname'[^?]*.js)
    * C:\git\MyFirstProject\Webresources\dist\\yourpublisher_\\yournamespace\\${foldername}\\${fname}
    * Click 'Save'
  * In command line:
    ```powershell
      npm run watch
    ```
  * Now refresh D365 and your local file will be served.