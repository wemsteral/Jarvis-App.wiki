**10:00 Stand Up**

Our aim today is to link local storage to our app so we have the ability to save settings and preferences for the user, this means they will not have to repeatedly enter information whenever they open the app. Due to the asynchronous nature of react native, we are having issues with only saving the data after the data is produced rather than before. Also, we will continue to work on connecting the calendar to the transcript. Currently we are able to ask for permission to access the phone's calendar as well as provide the calendar with a date to check.

For the morning, the tasks will be as follows:

**Alasdair:** Continue work on calendar.

**Ayelisha & Hannah:** Understand and implement local storage.

---

**1:30 Stand Up**

We have separated the Home and Settings screen into separate files in order to prepare for the local storage, as this will avoid future large-scale refactoring. 

**Ayelisha & Hannah:** With Async Storage we were having an issue with storing and retrieving multiple items at a time, however retrieving and and storing one at a time seems to work, so as this is a time-sensitive issue we will be doing this from now on. 

[Expo docs on async storage.](https://docs.expo.io/versions/latest/react-native/asyncstorage/)

**Alasdair:** Passing object from child to parent was difficult, specifically getting the assets of an object into the parent. This was resolved by using a conditional check, which checks that the object exists before rendering:

`${this.state.eventDetails && this.state.eventDetails.eventTitle}`.

---

**Retrospective**

Async storage is now set up and will save the user's name. We will be aiming to save both destination and speed rate of speech as well. Calendar is able to retrieve information and display the user's next appointment.