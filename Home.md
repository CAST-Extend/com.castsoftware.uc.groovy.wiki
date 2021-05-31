Welcome to the com.castsoftware.uc.groovy wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [Groovy versions compatibility](#compatibility)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [Metamodel diagram](#diagram)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
   - [List of quality rules - per technical criteria](#rulespertc)
- [Known issues](#knownissues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#releasenotes)

<a name="introduction"></a>
# Introduction 
This extension adds very basic support for **Apache Groovy**.        

<a name="situation"></a>
# In what situation should you install this extension?
When your application makes usage of Groovy and .groovy source files are delivered along with other client languages. This extension will **perform a very basic analyzis of these Groovy source files**.  
As resolution, linking and other aspect of analysis is not supported, it should not be used for Use cases like KD, quality assessments, AFP count.     

<a name="compatibility"></a>
# Groovy versions compatibility

This extension is compatible with all versions of Groovy.    

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 8.3.3 to 8.3.35, and will be also in future versions.
It relies on Universal Analyzer.   

<a name="supporteddbms"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 | CSS4| PG on Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)   |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)    | 

<a name="configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of a Universal analysis.
Since it does not bring its own discoverer, AIA need to **add manually a new Analysis Unit**, for Universal Analyzer, and select Groovy language as well as root of source files.

[Manual AU configuration]


<a name="operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
none.        
Groovy files will be analyzed where there live.

<a name="analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
* The UA engine will run on the selected source code, and save Groovy objects in the Analysis Service.
  * This task produces a log file, accessible from CMS GUI or from Console, and important to check.               

<a name="checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described above:
  * Errors should be fixed.
  * Warning messages should be explained or fixed        
Following Warning message is harmless (and expected): you should ignore them         
> Warning	MODULMSG ; Job execution	An unnamed object of type 'XXXXX' has been detected         


* Check Analysis Unit content
  * Check at least that the numbers of Groovy analysis unit is equal with the DMT package content (number of .groovy files)
  * Check that you have a decent number of Groovy Classes and Groovy Methods.   
In case of mismatch, there is likely a parsing error.
    
Sample AU content:

TOBE

<a name="expect"></a>
# What results can you expect?

Custom objects will be created in Analysis Service as follow:

<a name="objects"></a>
## List of custom objects
| ID          | icon     | Custom object type    | 
| ------------|:--------:|:----------------------|
| 2897004     |<img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.groovy/main/GroovyClass.ICO" alt="Class" width="32" height="32"> |Groovy Class         |
| 2897005     | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.groovy/main/GroovyInterface.ICO" alt="Interface" width="32" height="32">  |Groovy Interface |
| 2897006     | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.groovy/main/GroovyForm.ICO" alt="Form" width="32" height="32">  |Groovy Form |
| 2897007     | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.groovy/main/GroovyScript.ICO" alt="Script" width="32" height="32">  |Groovy Script|
| 2897008     | <img src="https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.groovy/main/GroovyScriptFunction.ICO" alt="Function" width="32" height="32">  |Groovy Function|

<a name="links"></a>
## List of links between custom objects
| link type       | Caller type     | Callee type     | Comment                                                         | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
| accessOpenLink  | Groovy Class & Interface   |  Groovy Class & Interface |                                            |
| inheritLink     | Groovy Class               | Groovy Class|                                                          |
| useSelectLink   | Groovy Class & Interface   | SQL Analyzer table or view |                                           |
| useInsertLink   | Groovy Class & Interface   | SQL Analyzer table or view |                                           |
| useDeleteLink   | Groovy Class & Interface   | SQL Analyzer table or view |                                           |
| useUpdateLink   | Groovy Class & Interface   | SQL Analyzer table or view |                                           |
| callGotoLink    | Groovy Function            | Groovy Form |                                                          |


<a name="diagram"></a>
## Metamodel diagram    

![Visio diagram](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.groovy/main/Groovy_Metamodel_diagram_Visio.png)

<a name="graphical"></a>
## Sample graphical view in Enlighten

![End to end Graphical View](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.groovy/main/ENL_Groovy_end2end_GV.png)


<a name="rules"></a>
## List of quality rules
none    


<a name="knownissues"></a>
# Known issues

- Severe limitations due to Groovy language not adapted for UA analysis.     

<a name="limitations"></a>
# Limitations and potential enhancements

- As UA technology does not provide type resolution, support of an Object-oriented language like Groovy is a challenge: lots of links will be missing.   
- Integrate 3rd party quality rules    
- See also the Excel document `Groovy study - TODO list.xlsx` in documentation folder    

<a name="releasenotes"></a>
# Extension versions Release Notes

## Version 1.0.0
2010   
Initial version for specific customer study.   

## Version 1.0.2
2020   
First release packaged as an extension, for specific customer usage.       

## Version 1.0.3
Initial public version. Preprocessor requires Perl env. to be installed, and CLI to be launched manually.   

