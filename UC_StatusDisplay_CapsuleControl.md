


Käyttötapauskuvaus-pohja

# Lähde

Tämä wiki-dokumentin runko pohjautuu seuraavaan lähteeseen. 

http://www.jhs-suositukset.fi/web/guest/jhs/recommendations/173

Kiitokset alkuperäisen tekijöille!


##Controlling the condition of the capsule
###Displaying the condition
The user see how is the condition of the capsule at the moment and some status diagram for example in past one hour or one day
![](https://www.lucidchart.com/publicSegments/view/57beea1e-107b-4666-bfba-c1856f3bb223/image.png)

###Borhan Amini.

  * 12.3.2016 / Versio 1.2
	
### User's roles
  * Role 1 ---> Admin ------> Login, Status change, Privacy control, Account control
  * Role 2 ---> Assistant --> Login, Status change, Privacy control, Account control
  * Role 3 ---> Normal -----> Login

note 1: Assistant granted the all rights of the account after the identification and authorization in case of emergency 

note 2: The number of normal user is limited, one admin, one assistant

note 3: It is possible for the one Admin user to own more than one capsule.

### Pre- requisites and conditions

  The user is logged into the application with their own passwords. The user has entered a serial number of a pet capsule in the system or used QR code. The system is requested the customer data from the customer database and opened them to the user's application. The current status automatically display in the home page and for more status diagrams the user select the <status diagram> button.


### Use case description
Step1.  Press the <status diagram> button from the home page of the app.

Step2.  New page (period options) opens

Step3.  Select one of the available options to make diagram (last one hour,last 24 hours, last week or etc.)

Step4.  The application analyzes the data and make diagrams

Step5.  The application display the diagrams

Step6. Back to the previous page

Step7. Back to the home page

***

### Exceptions
Excep 2. The application fail due to connection failure

Excep 3. The application fail due to the capsule's hardware or software damage

* In case of the Excep 1. the related alarm message will appear and system will continuously try to reconnect itself again to the capsule

* In case of the Excep 2. the related alarm message will appear and system recommend the predefined options to the Admin user to fix the problem

### End result
Everything went well, status diagrams are made and user could see them and the dynamic diagrams on the main page of the application displays on home page