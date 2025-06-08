# Scripts  
All scripts begin with **FMT:** (colon)  

## FMT:WriteOutputBuffers 
Writes the available testing output from $$FMT_Output and $$FMT_OutputSummary into the FMT::Output and FMT::Output_Summary global fields.  
Note: FMT::Output and FMT::Output_Summary must be on the layout and writable when this script is called. Simply drag FMTest from the addon pane to any layout you wish to add testing too.   

`You only need to run this script once all tests are completed. However, you can run as often as you like to see the results in near real time.`


**Parameters {'{empty}'}**

**Returns {'{JSONObject}'}**
* _success_ {'{JSONBoolean}'} true if the script has run successfully  
* _errorCode_ {'{JSONNumber}'} The FileMaker error if exists
* _errorMessage_ {'{JSONString}'} The message if exists



## FMT:Reset  
Resets all Global variables and fields used by FMTest  
   
**Parameters {'{empty}'}**  

**Returns {'{empty}'}**  