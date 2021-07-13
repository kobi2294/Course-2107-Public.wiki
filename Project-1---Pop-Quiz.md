# Project 1 - Pop Quiz in angular
## Overview 
In this project we will practice our skills in angular components, and reactive services to build an multiple answers exam. The user will be presented with one question after another and will have to choose an answer to each question from a list of possibilities. The application will present the list of already answered questions, with the selected answer and the result, and when all questions are answered, it will display a proper message with the final score.

In the following link you can find a presentations with the project details: 
- [Presentation](https://www.dropbox.com/s/rkhx8ge3lj5um6t/Description.pptx?dl=0)
- [Reactive Part](https://www.dropbox.com/s/h4rbkiz9zxa7461/Description.pptx?dl=0)

## Step 1 - Model
* Define the `Question` object as an interface as shown in the presentation
* Define a list of prebuilt question objects as a constant

## Step 2 - Layout
* Implement the global CSS as shown in class
* Implement the layout of the app component according to the instructions in the presentation


## Step 3 - Service
* Since the `QuizService` manages the entire application, implement all the data required for the application. 
* Create a single `BehaviorSubject` that holds the index of the current question
* Create methods to generate other observables, all calculated from the single behavior subjects using operators
    - current question index
    - current question object
    - previous questions array
    - is exam over
* Implement a method to "answer the current question" and notice that all other observables are automatically updated from it

## Step 4 - Current Question Component
* Create a component that presents the current question. It will receive it from the service as observable. When the user clicks an answer, call the service accordingly
    - Add the proper actions that the user may perform in the component and implement them
    - Implement the UI in the html
    - Style nicely
* Place the component in the root component layout
* Make sure the question presenter is only shown if the exam is still in progress
    - Modify app component to read this info from the service
    - Modify the app component template to present the current question presenter only if the quiz is not over

## Step 5 - The History Component
* Create the history component that presents all the questions asnwered so far
    - Read the data from the service
    - Implement the UI in the html
    - Style nicely
* Place the component in the root component layout

## Step 6 - The "Quiz Done" component
* Create the component
    - Read the "all answered questions" observable from the service
    - Create an observable derived from it with the correct score
    - Implement HTML
    - Style
* Place the component in the root component layout
    - Make sure it is only presented when the quiz is over



