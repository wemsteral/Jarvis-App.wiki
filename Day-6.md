#### 0930 Stand-up

Decided on the morning's job tickets: 

**Alasdair** - _finish traveltime component so it can be interpolated into app.js script_ 

The difficulty with this task was the passing of data from child up to parent component. It was solved by binding a new function to the App.js state, and passing a prop to it from via that method as a callback when setting the required data to state in the child component. This was achieved before lunch.

**Ayelisha** - _integrate the input field with the traveltime end point method_

This was solved by passing a new prop 'post code' (from within the state of App.js) as an argument to the getDestination function in the TravelTime component. The challenge lay in controlling the order of events, and was overcome by changing the existing componentDidUpdate function to a custom one, and calling it in componentDid_Update_. This was achieved before lunch.

**Hannah** - _Set up react navigate to add a new screen for settings page_

After some trouble with set up (the project not being able to identify the presence of the in-built 'React Navigation'), a fresh install and following the docs fixed the problem - https://reactnavigation.org/docs/en/hello-react-navigation.html

As a test, a setting for adjusting the speech speed was added via this guide - 
https://docs.expo.io/versions/latest/react-native/picker/

---

#### 1330 

MERGE TO DEVELOP

---

#### 1415 Team discussion

Led to the following pm jobs:

**Alasdair** - _Build calendar component capable of pulling local calendar IDs_  

Calendar component built and currently capable of pulling all calendar data and isolating IDs.

**Ayelisha** - _Research app memory to preserve user settings between app sessions_

AsyncStorage researched and currently stores data, now to retrieve it!

**Hannah** - _Merge different screens with master / settings page_

A tricky/longwinded merge complete. And implications linked to app memory identified in preparation to collaborate with Ayelisha on AsyncStorage.

