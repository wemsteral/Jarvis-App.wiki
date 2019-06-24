Day 2

#### 0930 Stand up 

Consisted of assessing our priorities, quickly decided on:

- Hannah & Ayelisha: _Set up continuous integration/continuous deployment_ 

- Alasdair & Max: _Set up Jest and/or Enzyme + test coverage_ 

#### Outcome

No problems were incurred during the setup of Travis, and Ayelisha deployed the app on expo's own platform, which upon being updated, consists of a QR code linking a potential client to the latest version (expo app required).

Jest was installed successfully with the help of the expo docs: https://docs.expo.io/versions/v33.0.0/guides/testing-with-jest/ 
This also included the configuration to include test coverage.

It transpired that Enzyme is a testing _utility_, not a framework. We felt Enzyme's 'shallow' module would be a good addition to our unit tests, as it isolates a chosen object and prohibits it from accessing dependencies. We ran into some issues upon installing it, and as a temporary measure, have excluded it from the current stack to prioritise the API spike and first feature test.

---

#### 1330 reflection

We reconvened to assess progress on the morning's jobs and decided on the next:

- Ayelisha & Hannah: _Continue working on the OpenWeather API data: pull data in, specify relevant fields and format/style on screen_
 

- Max: _Use the CityMapper API to render a journey time_ 

- Alasdair: _Use the native calendar API (provided by Expo as module) to access the phone's calendar data_ 


#### Outcome

- App now displays weather by temperature, time and related weather symbol.
- CityMapper API successfully implemented and displaying a demo journey.
- Encountered issues with the inbuilt calendar API as syntax is different and the documentation lacking. Seems to be a problem with permissions... 

--- 


#### 1645 Retro/To-do list for Day 3

- Create conditional 'Jarvis' advice based on weather (what to wear?) (for MVP)
- Splash screen (for MVP?) 
- Refactor file structure (components/utils file needed) to allow for multiple API calls and readable code.
- Decipher native API calls. 
- Model the structure of the travel time input (use current location? Work location entry in app?)



