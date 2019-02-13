# Introduction

The GroupSwitzerland application is a BPMN-Modeler based on bpmn.io (https://bpmn.io/toolkit/bpmn-js) with an integrated file manager which is run as an Azure WebApp. A logged in user can create, import, save, view, modify or delete models in his own repository. In the following documentation the architecture as well as the features of the application is explained. 
The development technology of the application includes PHP and mySQL.

**Authors:**

Antonino Lanaia, antonino.lanaia@students.fhnw.ch

Jaime Ramirez, jaime.ramirez@students.fhnw.ch

Justinus Dijkstra, justinus.dijkstra@students.fhnw.ch

Yannick Godat, yannick.godat@students.fhnw.ch 

# Project Background

# Architecture

# Features

* Password recovery via mail
* Import models

# Walkthrough

## Login Screen


![Login Screen](https://github.com/Godat94/SPM/blob/master/Screenshots/Login.png)


As soon as a user opens the link to the application he will land on the login screen. From there he has three different options to proceed.

#### 1. Sign Up / New User

![Sign Up](https://github.com/Godat94/SPM/blob/master/Screenshots/Sign%20Up.png)


To sign up in the GroupSwitzerland the following user information are needed:

* _Email:_
The email address of a user is needed to verify the account after signing up or in case the password needs to be recovered at one point.

* _Name & Surname:_
Needed for User identification

* _Date of Birth:_ 
Needed for User identification

* _Affiliation:_
Needed for User identification

* _Username:_
The username is needed to log in. Every username has to be unique.

* _Password & Confrim Password:_
Every username has a corresponding password. The password needs to be confirmed on a second line to prevent typos.

### 2. Login / Existing User
As soon as a user has signed up, he is able to login to our application by using his username and the corresponding password

### 3. Reset Password / Existing User

![Recovery](https://github.com/Godat94/SPM/blob/master/Screenshots/Password%20Recovery.png) _(Figure 3)_

If a registered user cannot remember his password, he has the chance to reset it by clicking on _Forgot Password_. After inserting his mail address he will receive a message with a link where he can reset the password (see figure XX).

![Recovery mail](https://github.com/Godat94/SPM/blob/master/Screenshots/Mail%20recovery.png)
 _(Figure 4)_

## File Manager



After successfully logging in to the application the user will land on the file manager page, where he gets an overview over all the models he has created or imported so far. On a first glance the user can see the name of the models, the creation date as well as the last modification date. 

From the file manager page a user has several options to proceed:

![File Manager](https://github.com/Godat94/SPM/blob/master/Screenshots/File%20manager.png) _Figure 5: File Manager_ 

### 1. Search Model / Existing Model
If a user searches a specific model he has the chance to find it faster by searching by the models name. This function comes in very handy if a user have saved or imported many different models. Without sorting the files , the manager shows always the newest model in a decreasing order.

### 2. Upload File / Import Model
By clicking on _Upload File_ the user is redirected to a new page where he has the possibility to import an existing model directly from his local computer to the application (See Figure 7). The file manager only supports bpmn-files therefore only these files can be uploaded.

![Upload File](https://github.com/Godat94/SPM/blob/master/Screenshots/Upload%20file.png) _Figure 7: Upload File_

### 3. New File / Create Model
By clicking on _New File_ the user is redirected to the modeler. From there a new model can be created and saved  afterwards. The explanation of how the modeler works can be found in chapter XXX of this documentation.

![New File](https://github.com/Godat94/SPM/blob/master/Screenshots/Modeler%20plain.png)_Figure 8: New File_

### 4. View Model

### 5. Edit Model

### 6. Delete Model










