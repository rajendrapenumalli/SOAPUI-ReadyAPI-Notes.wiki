### SoapUI Open Source
* Prerequisites
* Install SoapUI Open Source
* Understanding tool UI options and configurations
  
### SoapUI Pro
* Prerequisites  
* Install SoapUI Pro
* License Types and License Management
  * Do and Don'ts
* Understanding tool UI options and configurations
* Environments (Only available in Pro) 
* Events (Only available in Pro)
* Problems in Pro Version 

### SoapUI Project Management
* Workspace
* Project
* Interfaces
* Test Suite
* Test Case
* Steps

### SoapUI Property Management
* Property @ Global Level 
* Property @ Project Level 
* Property @ Test Suite Level 
* Property @ Test Case Level 
* Property as Steps

### SoapUI Project Creation Ways
* Building From Scratch Using empty project
  * Using Rest Request
  * Using Http Request
* Importing From a existing file
#### SOAP Project
* Building From WSDL File
#### REST Project
* Building From WADL File
* Building From Swagger Document


### Minimum Groovy Scripting Knowledge required
* Groovy Data Types
* Groovy Optional s
* Quick understanding of groovy Operators
* Conditional Statements
  * Groovy Truth
* Loops
* Collections
  * List
  * Map
  * Set
* Methods
* Closures

### SoapUI API Automation Script 
* Natural script execution flow
* Running a Step ,Getting Response and Extracting the Values,Using them to chain requests to achieve a flow
* Looping a step for a set of  values(properties) @ Project,Test Suite,Test Case
* Using Previous Step result in next step
### SOAPUI Internal Config Tweaks
* SOAPUI Config File
* SOAPUI Config Heap Settings Changing


### RestFul API Fundamentals
* Introduction
* Rest Resource
* Rest Request /HTTP Request
  * Request Format
  * Response Format
* Http Headers
  * Request Headers
    * Set-Cookie
    * Cookie
    * Content-Type
      * XML
      * JSON
      * txt
      * multipart
  * Response Headers
    * Content-Type
* Http Response Body
* Http URL, URI
* Http Methods
  * Non-Idempotent Methods
  * Idempotent Methods
* Http Status codes
* CRUD Operations vs DB Select ,Insert,Update and Delete

### SoapUI Assertions
* Response assertions
  * Response Content
    * For checking existence
    * For Not checking existence
  * Response Code  
    * For checking existence
    * For Not checking existence
  * With Regex Pattrens  

### Executing SoapUI API Automation From
* UI
* CLI

### SoapUI API Reporting Options
* Need For this 
* UI Options
* CLI Options



### SoapUI API -ANT Integration
* Need For this 

### SoapUI API -Maven Integration
* Need For this 

### SoapUI API Jenkins Integration


### SoapUI API 
* Debug Options
* testRunner
  * Getting Property via Script
    * Property @ Project Level 
    * Property @ Test Suite Level 
    * Property @ Test Case Level 
  * Setting Property via Script
    * Property @ Project Level 
    * Property @ Test Suite Level 
    * Property @ Test Case Level
  * Parameterize Request URL 
  * Parameterize Request Headers 
  * Parameterize Request Body 
  * Getting Response Data via Script and Parse it
    * via Groovy Slurper
  * Setting Response via Script and Parse it and extract value and use it for asserting
  * Creating Unique String Using:
    * Random String Generator
    * String Prefix+Date String
   * Setting Response via Script and Parse it and extract value and use it for asserting
  * Creating Unique Strings, File Names.
* Going Completely Groovy
    * Crafting GET Request Via Groovy
    * Crafting POST Request Via Groovy
    * Crafting UPDATE Request Via Groovy
    * Creating DELETE Request Via Groovy
* Triggering the Soap Requests through Groovy code 
* Data Generation

### Best Practices
* Coding Standards
* Reusable Script Libraries
  * For Data Loading
* Test Coverage
* Dynamically Load Properties Based On Environment (or property name passed from CLI)
* Optimizing Test Scirpts and Test Data Loading for Tooling Compatibility and Consistency 

### Other Important Things
* Test Design
* Data Driven Test
* Data Sinks
* Script as Property
* Composite Project Type

### Test Project Types
* Regression
* Smoke or Sanity or TestHarness
* End2End Integration

### Mocking Options



### References
* https://www.soapui.org/
* https://www.soapui.org/soapui-projects/soapui-projects.html
* https://support.smartbear.com/product-list/
* For to Download Any version: 
http://dl.eviware.com/ready-api/readyapi.htm#_ga=2.66966318.1674426005.1566699989-640310380.1566573205

### Sample Applications
* https://reqres.in/api/users?page=2
* https://petstore.swagger.io/