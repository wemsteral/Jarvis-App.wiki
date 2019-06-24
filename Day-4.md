## Week 1, Thursday 

### Morning Stand Up

We discussed a rough plan for the rest of projects to put the outstanding features in perspective

|Day |Plan |
|-|-|
|Thu|Refactor & Research|
|Fri| Add settings page |
|Mon| Implement appointments|
|Tue| Push notifications|
|Wed| Cushion / Reach: Voice command|

**The plan for today**
* Refactor code that has been written so far - we are happy with progress made so far but feel as though the main app file needs to be extracted out into separate components.
* Set up a clear file structure - we quite like the structure as set out in a  that Alasdair shared with the group previously
* Set up development branch so that we have a branch that we can push any significant changes up to but wanted to avoid merging features onto master that weren't complete
* Styling if time

**Plan for the morning**
We decided to remain in our current pairs for the refactor process:
* Hannah & Ayelisha: Refactor weather logic into a component
* Alasdair & Max: Refactor location logic into a component 

**Outcome**
As anticipated the refactor was quite a large task but by the afternoon the location logic was extracted out into a separate component which was great. 
The weather component was proving difficult as we were now faced with passing state back and forth between parent and child components. 

**Resources used in the morning**
* [React Native tutorial](https://pusher.com/tutorials/build-to-do-app-react-native-expo) that illustrated a file structure that we felt would be appropriate for our project.
* [Passing data between React components](https://medium.com/@ruthmpardee/passing-data-between-react-components-103ad82ebd17)

---


### Afternoon Stand Up

**Plan for the afternoon**
* Hannah & Ayelisha: Continue working on getting the weather report to work now that the weather is a separate component
* Alasdair & Max: Start working on implementing tests for the location component

**Outcome**
* The difficulties with passing data from the weather component led us to rethink the structure of the component, which has now been simplified. After speaking to another cohort member we moved all state to the main app and pass this in as props to the weather component and we feel like we are moving in the right direction.
* There were some blockers faced with testing (mocking and stubbing) but a better understanding of testing React Native apps. 

### Retro

Discussed blockers for the day and have a clear plan for how to move forward. Wanted to focus on what we had achieved to keep the momentum going that we had built. We anticipated refactoring being tricky before we got started and felt like we had made good progress and had learnt a lot during the dat.

*Todays Achievements*
* Extracted location component
* Understanding of testing
* Clear idea of travel time feature
* Extracted weather component 
* Almost there with the weather report
* Clear file structure
* Separated out API and colour details into a utility
* Managed to identify blockers and know when to use our resources (e.g coaches and other cohort members)
* Clear plan for moving forward with todays blockers
