Here are commonly asked questions for Open2Test 



* #### I am getting error -Selenium Utility file is not accessible. Check your Utility file in the given path  Zip File is closed

Please check the path of Utility file given in Setting.java file. 
 Confirm the Utility file name given in setting.java with file name available on the given path


* #### I am getting error Error Occurred in FindExecTestscript function \\Open2Test\Open2Test_Selenium\SampleScript\TestSuite\Test_Suite11.xlsx (The system cannot find the file specified) 
* ####  could not launch the Browser. Check the browser settings

Please confirm your Test suite file path given in utility excel file. 
Make sure that, Test suite file name given in utility file is same as actual in given folder   

* #### I am getting error  on console Script Name  DemoTest.xlsx
* #### Function can not called   E:\Open2Test\Open2Test_Selenium\SampleScript\TestCase\DemoTest.xlsx\DemoTest.xlsx (The system cannot find the path specified)
In utility file - for test script - we are giving path till folder level.
Here user has given path till file level. So in above case path need to change as  "E:\Open2Test\Open2Test_Selenium\SampleScript\TestCase\" in utility file.

* ####  I am getting error  on console
* #### Script Name  DemoTest.xlsx
* #### Function can not called   E:\Open2Test\Open2Test_Selenium\SampleScript\TestCase\DemoTest.xlsx (The system cannot find the file specified)
Here , In this case code is looking for script file - DemoTest.xlsx[ Mentioned in Test Suite] but it is not finding that script file in given path. 
Please confirm- script file name given in test suite file with actual file name 
please confirm - file is present on given path 

* #### Error - "Invalid File Format of Testsuite/ No Test Script to execute. Give the correct Testsuite/TestScript."
 As error clearly states that there is no test script to execute 
Check that , In Test suite , you have marked "r" against at least one script file. 

* #### I am getting error as  "Error Occurred in FindExecTestscript function null"

Check your Test Suite file - Control is not able to find any file name in test suite file.

* #### Error coming as E:\Open2Test\Open2Test_Selenium\SampleScript\TestOR\DemoOR1.xlsx (The system cannot find the file specified)Test end. 

This error will occur- when Object repository mentioned in Utility file has different [not matching ] name with actual object repository. 

* #### Error coming as  No proper Test Suite is defined in Selenium Utility file. Give the correct Test Suite name.
Error Occurred in FindExecTestscript function  (No such file or directory)
Could not launch the Browser. Check the browser settings
This three error may occur if, Test Suite field is kept blank in Utility file

* #### I am getting error "Report will not be printed. Check the file path.java.lang.StringIndexOutOfBoundsException: String index out of range:"
* #### No report is available in Report folder
Check your script - you may have use the keyword endloop , but there is no loop keyword against it. 

* #### What if, I use loop count as 0[zero]
script will go in infinite loop, 
First it will execute all records from test data file and then enter into infinite loop.
We can not expect the reports for same.

* #### What if, I have not given the Report path in utility file
Report will get generate in Temp folder - path given under   TempTestReportPath

* #### What if, no path is given for  temp report [ Summary Report path is given]
Script should get execute, When Summary Report path is given then Temp report is optional

* ####  What if, Summary report path as well as Temp report path is not given 
Error will display on console as - Could not launch the Browser. Check the browser settings. 

* #### Which Browsers are supported by Open2Test
IE [Internet Explorer], FF [Mozilla Firefox] and GC [Google Chrome]

* #### What if, We want to use safari [ browser other than ie, ff, gc]
As this is open source, you can update the code and add functionality to support Safari. Function setBrowser suppose to update as per requirement

* #### Why browser type variable in utility file has different combination like,   [ ie, ff, ][ie,gc,ff] etc.
We have implemented the multi browser support in Open2Test. We are not only supporting three different browsers for execution but also giving facility to run the script on three browser in single run.

* #### What will be the order of test script execution in terms of multiple browser execution?
Script will execute in same order as selected in utility file
i.e. if combination is -[ie, ff, gc]  script will execute first on ie, then ff and at last gc.
You can change the order in utility file, to change the order of execution

* #### Driver path- What if, I give the path till exe - e.g. \Open2Test\Open2Test_Selenium\SampleScript\Driver\iedriver.exe
Error will get generate  such as Check the Test Suite file contents  java.lang.NullPointerException

* #### Can We change the file name of Iedriver.exe and chromedriver.exe?
Unfortunately not as- in code, we have searched the exe file based on current name.
If at all - wants to change, then need to update the code

* #### What if, I don't have data base related testing
If you are not having database related testing then 
Fields like Database, host name, port number, username , and password fields are optional. You can keep this blank

* #### How Data base testing is handled in open2Test
Data base testing - is handled in Open2Test in the context  such as - user has table on screen and values from database need to confirm with the screen table 
in this scenario - user need to enter Database, host name, port number, username , and password in utility files. 
O2T etch the database vales [data set ] and save in to one temp excel files

* #### Which data base is supported by Open2Test for database testing?
MS SQL and MY sql is supported by open2Test

* #### What is Update option in Selenium utility file?
Update option is used to evaluate the excel formulas
suppose user has created the script file on 1 Jan 2017 and it has used the input as Date() function of excel file for any input filed. So Date() function will return the current date as input.
If user execute the script suppose on 3 Feb 2017 - in that case there are two options of user expectation 

* #### What is reusableComponents? Is it mandatory?
While executing the script end user may wants to jump into other script before finishing the current script file.
In that case - user can enter  folder path  where targeted script file is saved and
 in script file user need to use the callaction keyword to  enter the targeted file name 
This is optional