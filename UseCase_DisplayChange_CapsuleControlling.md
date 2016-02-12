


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

  * 12.2.2016 / Versio 1.1
	
### User's roles
  * Role 1 ---> Admin ------> Login, Status change, Privacy control, Account control
  * Role 2 ---> Assistant --> Login, Status change, Privacy control, Account control
  * Role 3 ---> Normal -----> Login

note 1: Assistant granted the all rights of the account after the identification and authorization in case of emergency 

note 2: The number of normal user is limited, one admin, one assistant

note 3: It is possible for the one Admin user to own more than one capsule.

### Pre- requisites and conditions

  The user is logged into the application with their own passwords. The user has entered a serial number of a pet capsule in the system or used QR code. The system is requested the customer data from the customer database and opened them to the user's application.


### Use case description
Step1.  Press the button of change status from the main page of the app.

Step2.  New page(Capsule settings) opens

Step3.  Select one of the available options to make changes

Step4.  Set the parameters and values to the desired

Step5.  Confirm the changes in order to execute them on the capsule

Step5.1 Confirm (Confirmation applied message appears)

Step5.2 Do not confirm and Back to the previous(capsule settings page)

Step6. Back to the Capsule settings page

Step7. Do the steps 3., 4., 5. and 5.1/5.2

Step8. Back to the main page

Step9. IF no error occurred the dynamic diagrams show the condition changing
***
Note 1: The parameters and values are limited to the certain max and min value.

Note 2: By reaching the max value of a parameter a warning appears

### Exceptions
Excep 2. The application fail due to connection failure

Excep 3. The application fail due to the capsule's hardware or software damage

* In case of the Excep 1. the related alarm message will appear and system will continuously try to reconnect itself again to the capsule

* In case of the Excep 2. the related alarm message will appear and system recommend the predefined options to the Admin user to fix the problem

### End result
Everything went well, changes are made and user could see the condition changing through the dynamic diagrams on the main page of the application