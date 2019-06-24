### Feature Freeze
Today is the final day of adding new features to the app. At end of play we won't be able to add any more functional code. 

### 0930 Stand-up
**Decided on the morning's job tickets in order to maximise the final day:**

_**Alasdair**_ - Finish off calendar, research push notifications and conditional page loading

_**Ayelisha & Hannah**_- Research lifecycle methods and implement async storage
***
**1330**
Merging current progress on to development

***
### 1430 Team discussion

This morning went well with AsyncStorage now up and running. User settings are being successfully stored in state when the app loads. 

There's a bug with updating the app once new settings have been entered you will have to close and reopened in order to see your updated details. 

Calendar is pulling through but a couple of tweaks need to be made to add a bit more detail to the component. Research into push notifications uncovered that we would need to implement a database which we unfortunately won't have time to implement.


**Decided on the following pm jobs:**

_**Hannah & Ayelisha**_ - Getting state to update with values from local storage and represented in the transcript.

_**Alasdair**_- Formatting calendar event dates and refactor code

### Retro
By the end of the day we had all features displaying on the homepage and are able to save user settings to local storage.

We realised that we hit the daily cap on the CityMapper API which is 50 calls per day so we had to get a new API to continue testing our features - this is where using a stubbed version of the API would have been useful.

During the day we faced quite a few blockers but using good communication across the team we were able to help each other get unblocked.

**Plans for tomorrow:**
* Refactoring code
* Styling components on both screens

**Resources**
[AsyncStorage](https://docs.expo.io/versions/latest/react-native/asyncstorage/)