# ASSIGNMENT-4

NAME: VURADI MADHUKAR REDDY CLASS ID : 47 TEAM :3-1
TEAM PARTNER DETAILS :SYED ,MD USMAN GANI CLASS ID:41 TEAM:3-1
--------------------------------------------------------------------------------------------------------------------------
# **CONTRIBUTION**
 
MADHUKAR REDDY: Web service 1 (uclassify) ,karma and jasmine test cases and UI
GANI : web service 2(Watson API),login and reistration page and yslow testing.

--------------------------------------------------------------------------------------------------------------------------


# Lab Assignment #4: Creating Login/Register, Webservices,Cordova Plugin and Karma unit test cases using Ionic framework Ionic Application

* First we need to Create an Ionic Application with empty template using Node JS terminal
* Next Go to the path where the application is present.
* Then Create a login and registration  page with email and password as the inputs
* Now Create a project in google Firebase and authenticate it with the login and registration page created in ionic
* User can register with the email and password that will be stored in the google firebase cloud
* After registering, the user can login with the email and password created and that will move to the Home Screen
We used two web services in this application.They are
1.Uclassify
2.Watson Api

-------------------------------------------------------------------------------------------------------------------------

# Web service-1 --- Uclassify

* This web service is used to tell the postivity and negativity of the text that is requested to the api
* User can enter his text either from his mobile or computer.
* After the text is entered when we press the search button we will be displayed with positivity and negativity of the content.
* The text can be of small size or of a long length.


-------------------------------------------------------------------------------------------------------------------------

# Web service-2 ---- Watson Api

* This webservice2 is used to get the details of the picture which we has uploaded.
* User can upload any picture either from phone or computer.
* Once the image is uploaded we can see the image on the screen.
* Once the request is made the api returns the elements that are there in the image.
* Under the image we can see the elements that are there in that image.


-------------------------------------------------------------------------------------------------------------------------

# Corodova OCR plugin Ionic

* From the home page we can move to the next page ,when we click the OCR plugin which is present to the right side of the screen.
* This plugin helps in taking the picture when the computer is connected to andriod phone or an emulator.
* we will be having a button to take the photo and an alert will be coming after taking the picture.

--------------------------------------------------------------------------------------------------------------------------

# Karma and Jasmine Unit Test cases

* We written three unit test cases for the login page using karma jasmine framework
* Move to the Ionic project and go to the node_modules folder
* Install the karma and jasmine modules using npm.
* Create karma.conf JS file using npm
* Next add the files of JS,ionic,ngcordova, javascript controllers and test cases into the karma config file
* After that we need to create three test cases in angular js file
* We have created test cases for username and password to check if the username is empty, password is empty and both username , password is empty
*At last the test cases are executed through the karma.conf.js file and results are executed in the console

--------------------------------------------------------------------------------------------------------------------------

# Testing using Yslow

* We have installed the Yslow from the google and started the application.
* From the Yslow testing we can get the following details.
  1.Results
  2.Grades
  3.Statistics.

------------------------------------------------------------------------------------------------------------------------

Images:

## login and registraion

![](https://github.com/Madhukar1268/assignment-4/blob/master/documentation/1.PNG)

## First page
![](https://github.com/Madhukar1268/assignment-4/blob/master/documentation/2.PNG)

## Output of first webservice
![](https://github.com/Madhukar1268/assignment-4/blob/master/documentation/3.PNG)

## Output of second webservice
![](https://github.com/Madhukar1268/assignment-4/blob/master/documentation/4.PNG)

## camera plugin
![](https://github.com/Madhukar1268/assignment-4/blob/master/documentation/5.PNG)

after writing testcases the output is like 
![](https://github.com/Madhukar1268/assignment-4/blob/master/documentation/6.PNG)

Karma config file code 
![](https://github.com/Madhukar1268/assignment-4/blob/master/documentation/7.PNG)

Testscript.js code
![](https://github.com/Madhukar1268/assignment-4/blob/master/documentation/8.PNG)

Testcases.js code
![](https://github.com/Madhukar1268/assignment-4/blob/master/documentation/9.PNG)

##  Yslow grading
![](https://github.com/Madhukar1268/assignment-4/blob/master/documentation/yslow%20grade.PNG)

##  yslow statistics
![](https://github.com/Madhukar1268/assignment-4/blob/master/documentation/yslow%20statistics.PNG)