# Jarvis

Below is a record of our processes and learning throughout the 2 weeks for our final project at Makers.

For each day, we will record our notes from the morning standup, the afternoon standup and the retrospective.

#### <a name="week1Monday">Week 1, Monday, Morning</a> 
The 2 week project was kick-started with a morning stand-up in which the following goals were decided:

Timetable:

| Time          | Designation   | 
| :-----------: | :------------:| 
| 9:30          | Standup       | 
| 12:30 - 13:30 | Lunch break   |   
| 13:30         | Standup       |    
| 16:45         | Retrospective | 

* Set up a ticketing system on github
* Investigate CICD tools and choose one
* Agree on a tech-stack


#### Reflections
As a a group, we quickly agreed on the features of the app, the MVP, and the route we would take to get there. By 12:00 we:
- Agreed on the features (weather, appointments, travel)
- Agreed on MVP (weather)
- Mocked out what the homepage of the app would look like (3 tiles - 1 tile per feature)
- Estimated how long it would take for each feature (complete 3 features by Friday, allowing 1 day as a cushion)
- Agreed to look into the following for week 2: push notifications and writing a script that will be read aloud by siri/alexa


---

#### Week 1, Monday, Afternoon

Having spent all morning and afternoon in close proximity to one another we decided that there was no need for an afternoon standup. We were all clear on what to do:

* One pair work on setting up a project that displayed "Hello World" on a phone, using SWIFT
* One pair work on setting up a project that displayed "Hello World" on a phone, using React-Native.js

---

#### Retrospective

The afternoon ran very successfully. By 15:30, we had decided upon react-native for the following reasons:

- Our familiarity with JS, therefore making it easier to learn react-native over SWIFT
- We have an android user on the team - therefore wanted to be inclusive by using a cross-platform language
- Fewer tools - no need for external simulator (e.g. Xcode) (when using Expo Quickstart CLI)
- Quick (and easy) set-up
- Good documentation
- The skills acquired in react-native can be applied to web dev (using react)
- Its application across industry

Interestingly, running [npm install -g expo-cli](https://facebook.github.io/react-native/docs/getting-started.html) prompted an error on 2/4 of our machines. The error was: `npm ERR! Error: EACCES: permission denied, access '/usr/local/lib/node_modules'`.

Some investigation eluded to the fact that the users who were getting errors needed to [change the ownership](https://stackoverflow.com/questions/45520853/permission-denied-when-installing-npm-module) of the node_modules directory.

Set up tools to investigate (and apply) on Tuesday morning:
- Continuous integration
- Continuous deployment
- Linter
- Test coverage

Other things to investigate:
- Weather API

---