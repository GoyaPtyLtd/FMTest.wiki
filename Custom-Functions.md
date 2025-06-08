---
sidebar_position: 1
---
# Custom Functions
All Custom Functions begine with **FMT.** (period)  

Custom Functions make up the 'testing' components. This allows you to write test scripts using as little or as much of FMTest's functions as you like.  

:::tip These Custom Functions update 3 main Global Variables as well as returning data  

**$$FMT** {'{JSONObject}'}  
All data and test results are stored here in JSON format allowing for intergration with other platforms   
**$$FMT_OutputBuffer** {'{text}'}  
Holds the Output text from FMT custom functions until the script FMT:WriteOutputBuffers is run  
**$$FMT_OutputSummaryBuffer** {'{text}'}  
Holds the Output Summary text from FMT custom functions until the script FMT:WriteOutputBuffers is run  

For general use, you don't need to know about them. However the effects on each of these globals is discussed in the Custom Function descriptions below.  
[More info about the $$FMT JSON structure etc in Under the Hood](under-the-hood.md)
:::



## FMT.DescribeTest  
`FMT.DescribeTest ( testcase_description )`  

Place before a set of Assertions that make up a test case.    
Essentially - declares the title of the test  

**Paramaters**  
* _testcase_description_  {'{text}'} Description of the test case you are testing

**Returns {'{JSONObject}'}**  
* _description_ {'{text}'} As passed into the function
* _assertions_ {'{JSONArray}'} Results of each Assertion in this test. Note: It is empty at this stage

**$$FMT**  
Adds the new test JSONObject to $$FMT.scripts[].tests[]

**$$FMT_OutputBuffer**   
Print the Description

**$$FMT_OutputSummaryBuffer**   
No change



## [FMT.Assert](#FMT.Assert)  
_This is not an actual custom function. However each of the FMT.Asset.X functions have this or similar format_

**Parameters**  
* _describe_thing_ {'{Text}'} Describe the thing you are asserting. If _value_ is a field, leave blank to equal the field name
* _value_ {'{Any}'} The actual value from your script or calculation
* _expected_value_ {'{Any}'} The expected value, or thing to find in thing such as the item  to find in a list
  
**Returns {'{JSONObject}'}**  
* _description_ {'{Text}'} As passed into the function
* _result_ {'{Boolean}'} The result of the test
* _failText_ {'{Text}'} Text indicating thing does not have the expected value

**$$FMT**  
Adds the new assertion JSONObject to $$FMT.scripts[].tests[].assertions[]

**$$FMT_OutputBuffer**   
Prints the resulting text from the test

**$$FMT_OutputSummaryBuffer**   
No change



## FMT.Assert.Equal  
`FMT.Assert.Equal ( describe_thing ; value ; expected_value )`  

Test that value = expected_value

**Parameters, Return and and Effects**   
[Assert Parameters, Returns and Effects](#FMT.Assert)


## FMT.Assert.NotEquals  
`FMT.Assert.NotEquals ( describe_thing ; value ; expected_value )`  
Test that value {'<>'}'} expected_value 

**Parameters, Return and and Effects**   
[Assert Parameters, Returns and Effects](#FMT.Assert)

## FMT.Assert.GreaterThan  
`FMT.Assert.GreaterThan ( describe_thing ; value ; expected_value )`  

Test that value > expected_value

**Parameters, Return and and Effects**   
[Assert Parameters, Returns and Effects](#FMT.Assert)

## FMT.Assert.LessThan  
`FMT.Assert.LessThan ( describe_thing ; value ; expected_value )`  
 
Test that value < expected_value

**Parameters, Return and and Effects**   
[Assert Parameters, Returns and Effects](#FMT.Assert)

## FMT.Assert.Empty 
`FMT.Assert.Empty ( describe_thing ; value )`  
 
Test that value is empty

**Parameters, Return and and Effects**   
[Assert Parameters, Returns and Effects](#FMT.Assert)

## FMT.Assert.NotEmpty 
`FMT.Assert.NotEmpty ( describe_thing ; value )`  

Test that value is not empty

**Parameters, Return and and Effects**   
[Assert Parameters, Returns and Effects](#FMT.Assert)

## FMT.Assert.HasJSONKey 
`FMT.Assert.HasJSONKey ( describe_thing ; json ; key )`  

Test that the JSONObject in json has a key named key

**Parameters, Return and and Effects**   
[Assert Parameters, Returns and Effects](#FMT.Assert)

## FMT.Assert.IsInList  
`FMT.Assert.IsInList ( describe_thing ; list ; value )`  
 
Test that value is in list

**Parameters, Return and and Effects**   
[Assert Parameters, Returns and Effects](#FMT.Assert)

## FMT.Assert.NotIsInList  
`FMT.Assert.IsInList ( describe_thing ; list ; value )`  

Test that value is not in list

**Parameters, Return and and Effects**   
[Assert Parameters, Returns and Effects](#FMT.Assert)
  

# Initialisers and Concluders

## FMT.InitTestScript 
`FMT.InitTestScript ()`  

Call at the start of your test script. 

**Paramaters {'{empty}'}**  

**Returns {'{JSONObject}'}**  
* _scriptName_ {'{JSONObject}'} 
* _tests_ {'{JSONArray}'} An empty Array
* _result_ {'{Boolean}'} The overall result of the script (initially true) 
* _testCount_ {'{JSONNumber}'} The number of tests made for this test script (initially 0)  
* _testPassCount_ {'{JSONNumber}'} The number of test passes in this test script (initially 0)  
* _testfailCount_ {'{JSONNumber}'} The number of test fails in this test script (initially 0)  
* _assertionCount_ {'{JSONNumber}'} The number of assertions made for this test script (initially 0)  
* _assertionPassCount_ {'{JSONNumber}'} The number of passes in this test script (initially 0)  
* _assertionfailCount_ {'{JSONNumber}'} The number of fails in this test script (initially 0)  

**$$FMT**  
Adds the test script details to $$FMT.scripts[]

**$$FMT_OutputBuffer**   
Prints the TestScript script name

**$$FMT_OutputSummaryBuffer**   
Prints the TestScript script name


## FMT.ConcludeTestScript 
`FMT.ConcludeTestScript ()`  

Call at the end of your test script, just before you exit script.  


**Paramaters {'{empty}'}**  

**Returns {'{JSONObject}'}**  
* _scriptName_ {'{JSONObject}'} 
* _tests_ {'{JSONArray}'} Results for all test Scenerios per 'FMT.DescribeTest' 
* _result_ {'{Boolean}'} The overall result of the script 
* _testCount_ {'{JSONNumber}'} The number of tests made for this test script (initially 0)  
* _testPassCount_ {'{JSONNumber}'} The number of test passes in this test script (initially 0)  
* _testfailCount_ {'{JSONNumber}'} The number of test fails in this test script (initially 0) 
* _assertionCount_ {'{JSONNumber}'} The number of assertions made for this test script
* _assertionPassCount_ {'{JSONNumber}'} The number of passes in this test script
* _assertionFailCount_ {'{JSONNumber}'} The number of fails in this test script

**$$FMT**  
No change

**$$FMT_OutputBuffer**   
Prints the script summary

**$$FMT_OutputSummaryBuffer**   
Prints the script summary


## FMT.InitTestSuite
`FMT.InitTestSuite ()`  

**Paramaters {'{empty}'}**  

**Returns {'{JSONObject}'}**  
The new $$FMT JSONObject

**$$FMT**  
Adds the test suite name

**$$FMT_OutputBuffer**   
Prints the test suite script name

**$$FMT_OutputSummaryBuffer**   
Prints the test suite script name

## FMT.ConcludeTestSuite   
`FMT.ConcludeTestSuite ()`  

Set a variable using this Custom Function after all Test Scripts have been run  

**Paramaters {'{empty}'}**  

**Returns {'{JSONObject}'}**  
The entire $$FMT JSONObject

**$$FMT**  
No change

**$$FMT_OutputBuffer**  
Prints conclusion info text

**$$FMT_OutputSummaryBuffer**  
Prints conclusion info text

---
# Helpers
---

## FMT.StartTimer  
`FMT.StartTimer ("MyTimer")`  

Starts a timer with the given name  

**Paramaters**  
* _identifier_ {'{text}'} The name of the timer. Default: The script name

**Returns {'{number}'}**  
The UTC milliseconds start time

**$$FMT**  
Adds 'identifierStartTime' to the current script JSONObject

**$$FMT_OutputBuffer**  
Prints "identfier: Timer Started"

**$$FMT_OutputSummaryBuffer**  
no change


## FMT.GetTimer  
`FMT.GetTimer ("MyTimer")`  

Get's the time in Milliseconds since the timer started   


**Paramaters**  
* _identifier_ {'{text}'} The name of the timer. Default: The script name

**Returns {'{number}'}**  
The milliseconds since the timer started

**$$FMT**  
Adds 'identifierEndTime' {'{JSONNumber}'} and 'identifierTotalTime' {'{JSONNumber}'} to the current script JSONObject    
If GetTimer is called more than once for the same identifier in the same test script it overwrites these values 

**$$FMT_OutputBuffer**  
Prints "identfier: xxxx ms"

**$$FMT_OutputSummaryBuffer**  
no change