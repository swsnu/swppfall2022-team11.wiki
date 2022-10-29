# Service Name : "The Letter of Cupid"
# Requirements and Specification Document
23/10/2022, Rev. 1.1 - Remove login and register, update User Interface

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
### Feature: Create a Love letter -sprint3

- Actors: lover user
- Precondition: clicked create letter button on the profile page
- Trigger: Click create letter button
- Scenario:
The page has parameter fields such as occasion, whom you are writing to, the info you want to include, etc that you would like Ai to know 
On the left, there is add your touch button where you can upload your own writing so Ai can generate letters in your style
- Exceptions: The user did not fill out must needed parameters(ex) occasion & whom you are writing to)
- Acceptance Test:
  - Given the user has filled out all the required fields to create letters
  - Create Button turns to heart and when the user clicks the button.
  - The user should see “Love letter is on the way” and loading bars.


### Feature: gift recommendation -sprint4
- Actors: users who have to find a gift for their lovers.
- Precondition: nothing
- Trigger: user has just written a letter with the occasion field filled.
- Scenario
The page asks the price range and gender who the present for
The page shos the list of recommend gift items
- Exception: If the user clicks the Don’t recommend button
- Acceptance Test:
  - If triggered by creating a letter with a certain occasion., rule-based gift recommendations and links to buy them will show up in the bottom half of the main profile page“ with the message “ “ 편지와 함께 선물도 전달하면 감동이 두배”

### Feature: Decorate Letter (편지지로 프린트) -sprint4
- Actors: user who has created a letter and wants to print it
- Precondition: user created a love letter before
- Trigger: click the “편지지로 프린트” button
- Scenario:
After, creating letters, There is a button “편지지로 프린트” and if the user clicks it. Pop-ups show up with a selection of handwriting fonts and backgrounds. 
Users have to select one each and click the print button 
- Exception: The user did not choose fonts or background
- Acceptance Test:
  If the user chooses fonts and background. “letter printed” will show up and a pdf file of the decorated letter will be downloaded

# User Interface Requirements
<img width="840" alt="스크린샷 2022-10-29 오후 11 03 43" src="https://user-images.githubusercontent.com/86117225/198835834-2e11c7cd-ed07-4f2a-80ce-9fe66a0e2087.png">
