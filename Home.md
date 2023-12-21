# Welcome to the TaskPlan wiki!

<!---
Intro
--->
# About Us

TaskPlan is a simple and intuitive app designed to help you manage your tasks effectively. Whether it's work-related projects or personal to-dos, TaskPlan has got you covered.
Features

- Easy to Use Task Input
- Innovative Task List
- Creative Calendar To Keep You In Check!

[Visit the TaskPlan website here!](https://ajb601.github.io/TaskPlan/)

<!---
A full-stack diagram showing interactions among front end(s), backend
(including at least authentication and database, and cloud functions (if
any)), and any external web APIs that the app uses;
--->

# How TaskPlan Works
## Full-stack Diagram

![TaskPlan Full-stack Diagram](https://github.com/ajb601/TaskPlan/blob/main/docs/images/TaskPlan%20Wiki%20Diagram.png)

<!---
The database schema
--->

## Firebase Realtime Database Schema
Here are how TaskPlan's database structure is designed and implement in the Firebase Realtime Database. Developers can use the provided schema and database layout to use TaskPlan database storage and entries
### JSON Schema
```
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "patternProperties": {
    "^[A-Za-z0-9]+$|^null$": {
      "type": "object",
      "patternProperties": {
        "^.+$": {
          "type": "object",
          "properties": {
            "Date": {
              "type": "string",
              "format": "date-time"
            },
            "Details": {
              "type": "string"
            },
            "Location": {
              "type": "object",
              "properties": {
                "Address": {
                  "type": "string"
                },
                "Mode": {
                  "type": "object",
                  "properties": {
                    "Car": { "type": "boolean" },
                    "Train": { "type": "boolean" },
                    "Walk": { "type": "boolean" }
                  },
                  "required": ["Car", "Walk"],
                  "additionalProperties": false
                }
              },
              "required": ["Address", "Mode"]
            },
            "Task Name": {
              "type": "string"
            },
            "Time": {
              "type": "string"
            },
            "Repeats": {
              "type": "object",
              "properties": {
                "Monday": { "type": "boolean" },
                "Tuesday": { "type": "boolean" },
                "Wednesday": { "type": "boolean" },
                "Thursday": { "type": "boolean" },
                "Friday": { "type": "boolean" },
                "Saturday": { "type": "boolean" },
                "Sunday": { "type": "boolean" }
              },
              "additionalProperties": false
            }
          },
          "required": ["Date", "Task Name", "Time"],
          "additionalProperties": false
        }
      }
    }
  },
  "additionalProperties": false
}
```
### How the schema is seen in the database
![TaskPlan Firebase Schema Screenshot](https://github.com/ajb601/TaskPlan/blob/main/docs/images/taskplanschemafirebase.png)

<!---
Screenshots of app screens and their supporting blocks. Complex blocks
are to have their own screenshot and subsection explaining them in
detail.
--->

## App Screen Code Blocks

### TaskPlanSignUp
![TaskPlan SignUp Code Blocks](https://github.com/ajb601/TaskPlan/blob/main/docs/images/TaskPlanSignUp.png)

### TaskPlanSignIn1
![TaskPlan SignIn1](https://github.com/ajb601/TaskPlan/blob/main/docs/images/TaskPlanSignIn1.png)

### TaskPlanHome
TaskPlanHome is the primary screen within the TaskPlan app. In the TaskPlanHome code blocks is where the travel time for a task 
is computed by querying the [Google Maps Distance Matrix API](https://developers.google.com/maps/documentation/distance-matrix/overview). 
The code queries the API when a user clicks on the task by calling a function for calling the API. The function is given a taskItem, which users a user ID to access the database, and retrieve the destination location for that task. The user's current location via GPS is stored as well. Then the Maps API query URL is built, including standard formatting and API key authentication, and then an HTTPS GET request is sent to the Maps Distance Matrix API. The API then returns a JSON object containing the results, and the code blocks parse through the JSON object to return the travel time from the function.

![TaskPlanHome1](https://github.com/ajb601/TaskPlan/blob/main/docs/images/TaskPlanHome1.png)

![TaskPlanHome2](https://github.com/ajb601/TaskPlan/blob/main/docs/images/TaskPlanHome2.png)

![TaskPlanHome3](https://github.com/ajb601/TaskPlan/blob/main/docs/images/TaskPlanHome3.png)

![TaskPlanHome4](https://github.com/ajb601/TaskPlan/blob/main/docs/images/TaskPlanHome4.png)

## TaskPlanTaskInputScreen
![TaskPlanInputScreen1](https://github.com/ajb601/TaskPlan/blob/main/docs/images/TaskInputScreen1.png)

![TaskPlanInputScreen2](https://github.com/ajb601/TaskPlan/blob/main/docs/images/TaskInputScreen2.png)

![TaskPlanInputScreen3](https://github.com/ajb601/TaskPlan/blob/main/docs/images/TaskInputScreen3.png)

![TaskPlanInputScreen4](https://github.com/ajb601/TaskPlan/blob/main/docs/images/TaskInputScreen4.png)

<!---
Whatever else a developer would need to contribute to your app.
--->
# Contribute
Developers can contribute to the TaskPlan app by:
1. Clone the Github Repo
2. Use the [thunkd tool](https://github.com/SupurCalvinHiggins/thunkd) to upload/push the TaskPlan app to your own new Thunkable project
3. When finished adding your edits, pull your modified app using thunkd, then add your modified files to a new branch on the TaskPlan repo
4. Create a pull request for your now branch, where your modified app will be reviewed by the team, then merged to the main app branch if approved