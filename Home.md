 ![GroupSwitzerland](https://github.com/Godat94/SPM/blob/master/Screenshots/GroupSwitzerland.png) 

# Introduction

The GroupSwitzerland application is a BPMN-Modeler based on bpmn.io (https://bpmn.io/toolkit/bpmn-js) with an integrated file manager which is run as an Azure WebApp. A logged in user can create, import, save, view, modify or delete models in his own repository. In the following documentation the architecture as well as the features of the application is explained. 
The development technology of the application includes PHP and mySQL.

**Authors:**

Antonino Lanaia, antonino.lanaia@students.fhnw.ch

Jaime Ramirez, jaime.ramirez@students.fhnw.ch

Justinus Dijkstra, justinus.dijkstra@students.fhnw.ch

Yannick Godat, yannick.godat@students.fhnw.ch 

# Project Background

The GroupSwitzerland application was developed as a student project where the agile software development framework SCRUM needed to be applied. The following documentation only explains the functions of the developed application and does not discuss the project management results.

# Architecture

![Architecture](https://github.com/Godat94/SPM/blob/master/Screenshots/Architecture.png)

Enclosed you can see the complete architecture and how the application is structured.  

The whole application runs on Swisscom (Schweiz) AG Microsoft Azure Cloud. The following two services are executed on the Microsoft Azure Cloud:


### Microsoft WebServices/WebApp
Short description:
Azure App Service is a service for hosting web applications, REST APIs, and mobile back ends. You can develop in your preferred language, such as: .NET, .NET Core, Java, Ruby, Node.js, PHP, or Python. Applications can be run and scaled with ease on both Windows and Linux-based environments. For Linux-based environments, see App Service on Linux. 

For our application we used the Web Service/WebApp (on Windows) which is directly integrated with the connection to the MySQL database. 
 
### MySQL Database
Short description:
Azure Database for MySQL is a relational database service in the Microsoft cloud based on the MySQL Community Edition database engine, versions 5.6 and 5.7. Azure Database for MySQL delivers:

* Built-in high availability with no additional cost.
* Predictable performance, using inclusive pay-as-you-go pricing.
* Scale as needed within seconds.
* Secured to protect sensitive data at-rest and in-motion.
* Automatic backups and point-in-time-restore for up to 35 days.
* Enterprise-grade security and compliance.

As you can see on the picture, every team member on the local laptop/PC had the possibility to publish a code directly to GitHub via GitHub Desktop which was linked to a text editor.

Through GitHub Desktop every team member can also get the current code from GitHub. That means the following functions are guaranteed:

* Commit
* Push
* Fetch
* Pull

As soon as a new user is registered, the MySQL database on the Azure is updated. This data is also visible locally on the MySQL Workbech.  So any team member can modify the database if needed (especially for testing purposes).

# Integrations, Packages & Libraries
The following integrations, packages and libraries are used:

* [PHPMailer - PHP Version 5.5](https://github.com/PHPMailer/PHPMailer/ The PHPMailer GitHub project)


* [ PHPMailer - RFC821 SMTP](https://github.com/PHPMailer/PHPMailer/ The PHPMailer GitHub project)

* [jQuery v3.3.1](https://jquery.com/)

* [Bootstrap v4.1.1](https://getbootstrap.com/)

(https://github.com/twbs/bootstrap/graphs/contributors)

(https://github.com/twbs/bootstrap/blob/master/LICENSE)

* [Bootstrap Grid v4.0.0-beta.2](https://getbootstrap.com)


* (https://bpmn.io/toolkit/bpmn-js/)
# Features

* Web development: PHP, HTML, JS, CSS/CSS3, mySQL

### User login

* Email verification
* Encrypted passwords
* Password recovery via mail

### BPMN-Modeler

* bpmn.io implemented
* Create a new model
* Save a created model
* Reopen a created model
* Import a model

### File Manager

* Manage all created/imported bpmn-files (view, edit, delete)
* Import models
* Every user has his own repository
* Search function

# MySQL script
The following script can be found in the database:
```


SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET AUTOCOMMIT = 0;
START TRANSACTION;
SET time_zone = "+00:00";




CREATE TABLE `files` (
  `id` int(11) NOT NULL,
  `user_id` int(11) NOT NULL,
  `name` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `created` datetime NOT NULL,
  `modified` datetime NOT NULL,
  `status` tinyint(1) NOT NULL DEFAULT '1' COMMENT '1=Active | 0=Inactive'
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;



CREATE TABLE `users` (
  `id` int(11) NOT NULL,
  `first_name` varchar(100) COLLATE utf8_unicode_ci NOT NULL,
  `last_name` varchar(100) COLLATE utf8_unicode_ci NOT NULL,
  `email` varchar(100) COLLATE utf8_unicode_ci NOT NULL,
  `username` varchar(50) COLLATE utf8_unicode_ci NOT NULL,
  `password` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `gender` enum('Male','Female') COLLATE utf8_unicode_ci NOT NULL,
  `dob` date NOT NULL,
  `picture` varchar(255) COLLATE utf8_unicode_ci DEFAULT NULL,
  `address` text COLLATE utf8_unicode_ci,
  `phone` varchar(15) COLLATE utf8_unicode_ci DEFAULT NULL,
  `affiliation` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `activation_code` varchar(50) COLLATE utf8_unicode_ci NOT NULL,
  `forgot_pass_identity` varchar(32) COLLATE utf8_unicode_ci NOT NULL,
  `activated` enum('0','1') COLLATE utf8_unicode_ci NOT NULL DEFAULT '0',
  `created` datetime NOT NULL,
  `modified` datetime NOT NULL,
  `status` enum('1','0') COLLATE utf8_unicode_ci NOT NULL DEFAULT '1'
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;


ALTER TABLE `files`
  ADD PRIMARY KEY (`id`);

ALTER TABLE `users`
  ADD PRIMARY KEY (`id`);


ALTER TABLE `files`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT;


ALTER TABLE `users`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT;
COMMIT;

```             


# Walkthrough

## Login Screen

As soon as a user opens the link to the application he will land on the login screen. From there he has three different options to proceed.

![Login Screen](https://github.com/Godat94/SPM/blob/master/Screenshots/Login.png)

#### 1. Sign Up / New User

To sign up in the GroupSwitzerland the following user information are needed:

* _Email:_
The email address of a user is needed to verify the account after signing up or in case the password needs to be recovered at one point.

* _Name & Surname:_
Needed for user identification

* _Date of Birth:_ 
Needed for user identification

* _Affiliation:_
Needed for user identification

* _Username:_
The username is needed to log in. Every username has to be unique.

* _Password & Confrim Password:_
Every username has a corresponding password. The password needs to be confirmed on a second line to prevent typos.

![Sign Up](https://github.com/Godat94/SPM/blob/master/Screenshots/Sign%20Up.png)

By clicking on _Create Account_ the user receives an email to the corresponding email address. To be able to log in he needs to activate his account by clicking on _Confirm Email_ in the email. 

If the email address is not confirmed, a user is not able to log in to the application. This is due to a column in the database which is called _Activated_. This is a boolean column which only has the values 0 (false) and 1 (true). The value before activation via mail is always 0 but as soon as the email address is verified it turns to 1 and the user is able to log in. 

##### Database before activation
![Database before Activation](https://github.com/Godat94/SPM/blob/master/Screenshots/DBNotActivated.png)

##### Verification mail
![Confirmation](https://github.com/Godat94/SPM/blob/master/Screenshots/Mail%20confirmation.png)

After clicking on the link in the mail the value in column _Activated_ changes to 1 and the user is able to log in.

##### Database after activation
![Database activated](https://github.com/Godat94/SPM/blob/master/Screenshots/DBActivated.png) 

### 2. Login / Existing User
As soon as a user has signed up, he is able to login to the application by using his username and the corresponding password.

![Login with User Credentials](https://github.com/Godat94/SPM/blob/master/Screenshots/Login%20w%20Data.png)

### 3. Reset Password / Existing User

If a registered user cannot remember his password, he has the possibility to reset it by clicking on _Forgot Password_. After inserting his email address he will receive an email to that corresponding email address.

![Recovery](https://github.com/Godat94/SPM/blob/master/Screenshots/Password%20Recovery.png) 

The email contains a link which has to be used to reset the password.

![Recovery mail](https://github.com/Godat94/SPM/blob/master/Screenshots/Mail%20recovery.png)

After clicking on the link, a new password can be set. The password needs to be inserted a second time for confirmation purposes.

![Reset Password](https://github.com/Godat94/SPM/blob/master/Screenshots/Reset%20password.png)



## File Manager

After successfully logging in to the application the user lands on the file manager page, where he gets an overview over all the models he has created or imported so far. On a first glance the user can see the name of the models, the creation date as well as the last modification date. 

From the file manager page a user has several options to proceed:

![File Manager](https://github.com/Godat94/SPM/blob/master/Screenshots/File%20manager.png) 

### 1. Search Model / Existing Model
If a user searches a specific model he has the chance to find it faster by searching by the models name. This function comes in very handy if a user has saved or imported many different models. Without sorting the files, the manager always shows the newest model in a descending order.

### 2. Upload File / Import Model
By clicking on _Upload File_ the user is redirected to a new page where he has the possibility to import an existing model directly from his local computer to the application. The file manager only supports bpmn-files, therefore only these files can be uploaded. In the following example the file named "diagram.bpmn" is uploaded.

![Upload File](https://github.com/Godat94/SPM/blob/master/Screenshots/Upload%20file.png) 

As soon as a file is uploaded it appears in our database and can be viewed and edited in the file manager on the application. 

#### User View

![User View Upload File](https://github.com/Godat94/SPM/blob/master/Screenshots/UploadFileManager.png)

#### Database View

![Database View Upload File](https://github.com/Godat94/SPM/blob/master/Screenshots/DBImportFile.png)

### 3. New File / Create Model
By clicking on _New File_ the user is redirected to the modeler. From there a new model can be created and saved  afterwards. The explanation of how the modeler works can be found in chapter XXX of this documentation.

![New File](https://github.com/Godat94/SPM/blob/master/Screenshots/Modeler%20plain.png)
### 4. View Model
By clicking on _View_ the corresponding model is opened in a new tab of the web browser. This function only serves as a preview of the model so it can not be modified directly through the "view"-function. 

![View Model](https://github.com/Godat94/SPM/blob/master/Screenshots/View%20Model.png)

### 5. Edit Model
By clicking on _Edit_ the corresponding model is opened in the model-viewer. This gives the opportunity to make  changes to existing models and save them afterwards.

![Edit Model](https://github.com/Godat94/SPM/blob/master/Screenshots/Edit%20Model.png)

In this picture you can see that changes were made to the model which was shown in _4. View Model_.

### 6. Delete Model
The last function of the file manager is deleting an existing model. As soon as a model is deleted it can not be restored.

## Modeler

The modeler in the GroupSwitzerland application is based on the bpmn.io toolkit (https://bpmn.io/toolkit/bpmn-js). By using this toolkit a working BPMN-modeler, which includes all necessary modelling functions, was implemented. New models can be created easily and quickly. Compared to bpmn.io webpage, there is only one small difference. In the GroupSwitzerland application models are saved directly in the database of the app and not on the local computer of the user as it was on bpmn.io. 
By clicking _Save BPMN Diagram_ the model is directly saved in the users repository and can be found in the file manager. Every model which is saved needs to have a unique name. If there is already another model with the same name, the newly created model needs to be saved under a different name.

![Save Model](https://github.com/Godat94/SPM/blob/master/Screenshots/SaveFileName.png)

As soon as the model is saved, it immediately appears in the user's file manager. This shows that the application successfully communicates with the connected database.

#### User view

![User view new diagram](https://github.com/Godat94/SPM/blob/master/Screenshots/FileManagerNewDiagramm.png)

#### Database view

![Database view new file](https://github.com/Godat94/SPM/blob/master/Screenshots/DBNewFile.png)


## Account

The last function of the GroupSwitzerland application is to show user details by clicking on _Account_ in the menu bar. The first page shows the data which was entered in the sign up process except for the password. From there the user can change his account details or he can change his password:

![User Account](https://github.com/Godat94/SPM/blob/master/Screenshots/User%20account.png)

### Profile / Change Account Details
If the account details of a user need to be changed the user can click on the three dots and choose _Profile_. Besides uploading a profile picture he can also change his user information on this page. The following picture shows that the username is changed from _Jack_Johnson_ to _Johnson_. Since the username was changed the user is only able to login to the application with this new username. The changes that were made are immediately visible in the database.

![Update User Information](https://github.com/Godat94/SPM/blob/master/Screenshots/Update%20User%20Information.png)

#### Database View

![DB View Update User](https://github.com/Godat94/SPM/blob/master/Screenshots/DBUpdateUser.png)

### Settings / Update Password

By clicking _Settings_ the user can update his current password. Therefore, he just needs to enter the current as well as the new password twice, again to confirm correct entry of the password. As soon as the user saves his new credentials he can only log in with those.

![Update Password](https://github.com/Godat94/SPM/blob/master/Screenshots/Update%20Password.png)


# Tools and Software
The following tools and software has been used for implementing the incident management process.

| Tools / Softwares / Services | Description |
| ------------- | ------------------ |
| Microsoft Azure | The whole application is hosted on Microsoft Azure. This service is provided by Swisscom (Schweiz) AG. Because the student version of Microsoft Azure was not sufficient for our requirements.|
|Microsoft Azure WebServevices/WebApp | The WebServices /WebApp service from Microsoft Azure is used to make the whole application run functionally.|
| MySQL database on Microsoft Azure| As database we have taken the MySQL database which is on the Microsoft Azure. This service is financed by Swisscom (Schweiz) AG and costs 27.20 per month.|
| MySQL Workbench 8.0 CE| The MySQL Workbench is used to manage the database locally. All changes made on the Azure by the application are also visible locally. This allows an easier editing of the database.|
| GitHub| Github is used for collaboration and versioning of the programming code. We made a public GitHub account for working together in a team. The GitHub account must be public to communicate with the Microsoft Azure.|
| GitHub Desktop| For pushing and pulling the code we used GitHub Desktop. We linked the GitHub Desktop with our text editor programs (Brackets and Sublime Text) so that we could see the changes cleanly in one program.|
| Brackets and Sublime Text| For editing the code/script we used Brackets and/or Sublime text. These are both open source text editors with good features (like auto complete) which made scripting easier for us.|
|Kudu Services running on Azure | So we could customize certain logs on the cloud.|

# License
- [Apache License, Version 2.0](https://github.com/DigiBP/digibp-archetype-camunda-boot/blob/master/LICENSE)
- [Microsoft Azure, 19.02 Rlease](https://azure.microsoft.com/de-de/free/search/?&OCID=AID719822_SEM_UQoyzSfH&lnkd=Google_Azure_Brand&dclid=CjgKEAiA45njBRDwt-Xu16OAmWcSJAAogVGQCnbMjSQdfoavcDHHfb9rnKyhvRwRYBguEfExwk0PJ_D_BwE)

# Speciality
* In order for the bpmn Modeler to work smoothly on the Microsoft Azur(with the right configuration), a file (web.config) must be stored on the www root directory of the Azur with the following script:
```
<configuration>
   <system.webServer>
      <staticContent>
         <remove fileExtension=".bpmn"/>
         <mimeMap fileExtension=".bpmn" mimeType="application/bpmn+xml" />
      </staticContent>
   </system.webServer>
</configuration>
```

* So that all possible people (IPs) can access the application with all possible devices, an AllowAll IP configuration was created on the MySQL database that looks like this:
![Allow all IP](https://github.com/Godat94/SPM/blob/master/Screenshots/AllowAllIp.png)

This could not be pushed via GitHub.


# Known Issues
* The database shows a different time when the data is entered. This is because the server is somewhere in America and so the time difference is 9 hours.
* As the email verification goes via SMTP server, Google sometimes raises an alarm and blocks the extra created email address (noreply.groupswitzerland@gmail.com) for this application. This means that the password has to be changed on the account of the email if this happens. 
