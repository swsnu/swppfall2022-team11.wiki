# Service Name : "The Letter of Cupid"
# Requirements and Specification Document
13/10/2022, Rev. 1.0 - initial version

# Project Abstract

Love is important in our lives but also difficult and time-consuming. Our service is designed to help those who have difficulties in love. The main feature is to write a love letter by A.I. There are still many people who write letters on anniversaries, birthdays, or when they have to apologize. Our service will write a fancy letter in their style by A.I. Also, you can print this letter as a PDF by decorating it as if it was handwritten. In addition to that, it recommends you some gifts for your lover. In this way, our service helps you have a successful relationship by supporting these various features.

# Customer
- Someone who has a hard time dating

- Someone who wants to take care of love in their busy daily life

# Competitive Landscape
1. A ghostwriting of a love letter - some services ghostwrite a love letter ex. Kmong. But our service is ghostwritten by A.I. It has lower cost, and supports automatic generation quickly.

2. A.I. writing program - there are many nice A.I. writing programs, but our service is specialized in writing a love letter, so our service is expected to have better quality in generating love letters.

3. Apps for Couples - There are some programs for couples ex.Between. These programs support chatting, memo, and photo management for the couple. Our service is for someone in love but it helps with something that can not be shared with their other half.

# User Story
### Feature: Create a Love letter

- Actors: lover user
- Precondition: user must be registered and logged in and clicked create letter button on the profile page
- Trigger: Click create letter button
- Scenario:
The page has parameter fields such as occasion, whom you are writing to, the info you want to include, etc that you would like Ai to know 
On the left, there is add your touch button where you can upload your own writing so Ai can generate letters in your style
- Exceptions: The user did not fill out must needed parameters(ex) occasion & whom you are writing to)
- Acceptance Test:
  - Given the user has filled out all the required fields to create letters
  - Create Button turns to heart and when the user clicks the button.
  - Then the user should see “Love letter is on the way” and loading bars.

### Feature: Register
- Actors: lover users who want to use the service
- Precondition: None
- Trigger: Click the Register button
- Scenario:
The main page of our service has a register/login button and if the user clicks the register button, the page is routed to the registration form page
On the registration form page, the user can fill in field information about the lover which will be used for other features.
- Exceptions: The user did not fill out the required parameter or there is a user with the same ID 
- Acceptance Test:
  1. if the user clicks the register button, the user will be routed to the registration form page
  2. If the user has filled all the required fields unfilled optional field will be filled with default data), The user should see “You are registered alarm”, and be directed to the login page
  3. If Exceptions occur, the user would see “Register Failed, & Reasons of failure”


### Feature: Login
- Actors: Lover user who wants to use the service
- Precondition: user must be registered 
- Trigger: Click the login button on the main page
- Scenario:
The Login page has 2 fields (ID & PW) and Login button. 
The user fills in ID/PW and clicks the login button.
- Exceptions: 
  1. User did not fill out an ID or PW
  2. There is no user registered with the given information
- Acceptance Test:
  - Given the user has filled correct ID/PW of a registered user, the User will be routed to the Main profile page 
  - If an Exception occurs the user will so “Login failed & @reason of failure”

### Feature: gift recommendation
- Actors: users who have to find a gift for their lovers.
- Precondition: user must be registered and logged in 
- Trigger:  due date until the anniversary is less than 15 days according to info the user has written during the registration process. Or use has just written letter with occasion field filled.
- Scenario
This feature would be rendered on the bottom half of the main profile page
- Exception: If the user clicks the Don’t recommend button
- Acceptance Test:
  - If triggered by the due date, rule-based gift recommendations and links to buy them will show up in the bottom half of the main profile page“ with the message “ 기념일이 얼마 남지 않았습니다.
  - If triggered by creating a letter with a certain occasion., rule-based gift recommendations and links to buy them will show up in the bottom half of the main profile page“ with the message “ “ 편지와 함께 선물도 전달하면 감동이 두배”

### Feature: Decorate Letter (편지지로 프린트)
- Actors: user who has created a letter and wants to print it
- Precondition: user must be registered and logged in and created a love letter before
- Trigger: click the “편지지로 프린트” button
- Scenario:
After, creating letters, There is a button “편지지로 프린트” and if the user clicks it. Pop-ups show up with a selection of handwriting fonts and backgrounds. 
Users have to select one each and click the print button 
- Exception: The user did not choose fonts or background
- Acceptance Test:
  If the user chooses fonts and background. “letter printed” will show up and a pdf file of the decorated letter will be downloaded

# User Interface Requirements
![유저인터페이스 001](https://user-images.githubusercontent.com/86117225/195555064-d10c1bdb-b747-4a5c-8f3c-77b06d4fa8b4.jpeg)
