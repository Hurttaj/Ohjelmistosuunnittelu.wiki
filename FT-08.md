# Feature: Capsule Controlling

* Responsible person: Borhan Amini
* Status (proposal)

### Description

* According to the installed equipment the capsule is smart. It means that the capsule and its related application allows the user to remote controlling a variety of aspects of the capsule.
* For example the user can control temperature, humidity and lightening of the capsule watering and feeding the pet or even the motion. 


### Use Cases

These use cases can be used for the approval tests or as the basis for them.

* [Status Change](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki/UC-07)
* [Status Display](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki/UC-08)

### User Stories

* _As a user I would like to remote control the current status of the capsule anywhere and anytime_
* _As a user I would like to be able to change the temperature_
* _As a user I would like to be able to change the humidity_
* _As a user I would like to be able to change the lightning_
* _As a user I would like to be able to change the rate amount of watering and feeding_

### Functional requirements
| RequirementID | Requirement |
|----------------|----------|
| TV-FT08-0001 | The Admin user must be able to control the current condition of the capsule |
| TV-FT08-0002 | The Admin user must be able to set up rules due to watering and feeding the pet |
| TV-FT08-0003 | The Admin user must be able to set up different aspect of feeding for example: Feeding interval and amount of each time feeding |
| TV-FT08-0004 | The application must be able to show the temperature in Celsius and Fahrenheit |
| TV-FT08-0005 | The application must be able to calculate the level of water in Liter |
| TV-FT08-0006 | The application must be able to calculate the level of food in Kilogram |
| TV-FT08-0007 | It must be possible to do the aspect controlling process with voice command by device microphone |
| TV-FT08-0008 | The condition controlling process completed only after change confirmation |
| TV-FT08-0009 | The motion sensor detect the motion |
| TV-FT08-0010 | The lightening of capsule is connected to the motion sensor |

### Non-functional requirement
| RequirementID | Requirement |
|----------------|----------|
| TV-FT08-0001 | The changing should start in the capsule under 10 seconds |
| TV-FT08-0002 | There is progress bar that shows the status changing progress |
| TV-FT08-0003 | The task done message will appear when the changing progress is completed |
| TV-FT08-0004 | The error message will appear when the system can not complete the changing progress |
| TV-FT08-0005 | The tolerance between the given value and the implemented value can not be high |
| TV-FT08-0006 | The tolerance of the temperature is ±1 degree in Celsius |
| TV-FT08-0007 | The tolerance of the humidity is ±5 percent |

### Related Test Case

* [TC-06](TC-06)