**09:45 Stand Up**

We discussed what is vital for completing our MVP, coming to the decision that a basic daily report containing the information on the weather is a good demonstration of the purpose of our app. The daily report will be read aloud to the user depending on whether they select 'Tell me' when prompted. Furthermore, we decided that testing should be prioritised later today to ensure our coverage is sufficient. 

For the morning, the tasks will be as follows:

**Alasdair:** Linking the weather to specific location coordinates for a more accurate reading.

**Ayelisha & Hannah & Max:** Research expo speech to read transcript aloud.

---

**13:30 Stand Up**

We have added a 'Tell me' button which gives a successful weather reading using `expo-speech` as well as making good progress with understanding how to implement an API that can detect location coordinates (useful for future features, like travel descriptions). After discussion and whiteboard brain-storming we have decided on the layout we want to pursue for the transcript and will begin to apply that in the afternoon.

We did have an issue with the speech being triggered by a button, as it was automatically running the speech. This was eventually solved by passing the function as a callback, as shown [here](https://stackoverflow.com/questions/45883625/react-native-button-onpress-not-working/45883668).

In the afternoon we will therefore be working on:

**Alasdair:** Connecting to native API to get phone location coordinates.

[Detailed walkthrough: creating an app using a map API.](https://www.youtube.com/watch?v=01FuE1RnajY&pbjreload=10)

**Max:** Changing text of transcript depending on the time of day (morning, afternoon, evening).

[Find the current time in RN.](https://aboutreact.com/react-native-get-current-date-time/)

**Ayelisha & Hannah:** Replacing sample weather API with real-time API. Updating transcript text (add weather type for respective hours). Potential styling of 'Tell me' button.

[Adding dynamic imports in RN](https://dev.to/emilios1995/dynamic-imports-in-react-native-9k5) (useful for changing image displayed depending on weather).

[Adding a .env variable to a RN project.](https://github.com/zetachang/react-native-dotenv)

---

**Retrospective**

Ultimately we have made great progress with our goals today. However, we did not have time to focus on testing with Jest, so will therefore aim to do this tomorrow.