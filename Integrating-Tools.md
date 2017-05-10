# Integrating Tools

Tools must be added to an IFS tool list to be able to run. 
 * Language related tools should be appended to [toolList.json](https://github.com/ian-james/IFS/blob/master/ifs/tools/toolList.json)
 * Programming related tools should be appended to [toolListProgramming.json](https://github.com/ian-james/IFS/blob/master/ifs/tools/toolListProgramming.json)

For simple integration, i.e. basic input types and form data, it is sufficient to write your tool as described in [Creating Tools](https://github.com/ian-james/IFS/wiki/Creating-Tools/). If your tool is more complex and requires additional views, preferences options, etc. then you will need to hack in the necessary elements.

Tools should be added to a new subdirectory in `ifs/tools/`.

## Example JSON Tool Item

```javascript
{  // A Single Tool Item
    "displayName": "Tool Name",                     // The user-friendly name of your program
    "description": "Short description of tool.",    // The user-friendly description of your program/tool
    "author": "John Smith",                         // Full name of the author(s) of the program
    "copyright": "Copyright © year",                // Copyright declaration
    "license": "Name of license",                   // Name of license, e.g. "ISC License", "GPLv3", "Public Domain"
    "licenseFile": "path/to/LICENSE.txt"
    "progName": "path/to/tool",                     // Full path name to file ( * Temporary * )
    "progfullName": "path/to/tool"                  // Full path name to file 
    "runType": "cli",                               // Type whether visual, cli or other.
    "parseCmd": "",                                 // A command to parse extra data if needed, else leave blank
    "defaultArg": "-a",                             // The command line arguments the tool should always run with
    "fileArgs": "--infile",                         // The command line argument that specifies a file (if necessary)
    "options" : [                                   // An array of options, that will be displayed in the UI
        {
            "displayName": "Parameter 1",               // The user-friendly name of the option to be passed to the tool
            "type": "select",                           // Form input type, can be "select", or "checkbox"
            "values": [ "value1", "value2"],            // Array of selectable values, in case of select input type
            "name": "tool-select-name",                 // The unique name the option should be referenced by in the HTML form
            "arg": "--arg1",                            // The command line argument that should be specified if the user enables it in the UI
            "params": ""                                 // Parameters is build up with all the arguments and values
        },
        {                                           // More than one option object may be specified
            "displayName": "Parameter 2",
            "type": "checkbox",                         // Checkbox state will toggle the following argument
            "name": "tool-checkbox-name",
            "arg": "--use-this-flag",                   // This argument will only be passed if the checkbox is checked
            "params": ""
        }
  ],
}
```

### Special Form Data
Please review basicParse function in https://github.com/ian-james/IFS/blob/master/ifs/app/components/Tool/buildTool.js if you require additional more intensive form data for your tool.

## New Views
If your tools requires an alternative view, i.e. is a new visualization or is not intended to be integrated into existing views, you will have to manage the route information passing information between the feedback filter system and the end route. Please review how the feedback route receives data to integrate your new view.