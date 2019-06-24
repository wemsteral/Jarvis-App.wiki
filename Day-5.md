### Morning Stand-Up

**Plan by midday:**
- Merge weather feature onto development branch
- Send code for location feature to Hannah and Ayelisha to incorporate into the weather feature
- Push return data from current location into weather feature
- Build travel time feature
    - current location
    - destination
    - travel time
    - then refactor component by extracting logic


### Afternoon Stand-up:
**Achievements**
**Ayelisha & Hannah**
- weather feature looks at current coords (using the current location method)
- updated the styling for the app
    - background
    - button 
    - general weather
- weather transcript less robotic

**Alasdair & Max**
- separation of methods within travel time component:
    - current location
    - destination (currently hard-coded)
    - travel time

**Plan for rest of day**
- merge weather feature onto development branch
- merge travel time feature onto development branch
- update transcript to read out travel time 
- calendar feature
- add field onto home screen for destination (which will overwrite hard-coded destination)
    - once this has been achieved, separate input field onto separate page

### Retro:
**Achievements:**
- input field on homepage for destination address
- investigated react navigation of multiple pages
- travel time is now displayed on homepage




Alasdair and Max faced a problem relating to asynchronous functions and the order in which they are called.

They tried writing the following code

    `state = {`
      `currentLocation: null,`
      `destination: null,`
      `errorMessage: null, `
      `dataSource: null`
    `};`


  `componentDidMount() {`
    `// NB below async = gamble! fix if possible. `
    `this.getDestinationAsync().then(() => {;`
      `this.getLocationAsync().then(() => {`
        `this.getTravelTimeAsync(`
          `this.state.currentCoords.lat,`
          `this.state.currentCoords.long,`
          `this.state.destinationCoords.lat,`
          `this.state.destinationCoords.long`
        `);`
      `});`
    `});`
  `}`

But got the following error: can’t see value output coords from top scope.

Overcame this by articulating the problem concisely to cohort member and them pointing out that we need to bind(this): 


> so you mount your component
> and then react is like oh you've got a componentDidMount function, i'll do that quickly
> then it goes inside that function
> and you're like
> can you call this function please
> but javascript is like
> i can't see those i'm inside `this` function
> this, to me, does not have those functions
> so you say ok react
> when you construct the class
> bind `this` global level to the method
> so you get all my methods and state available inside `this`

SOLUTION

`constructor() {`
    `super()`
    `this.getLocationAsync = this.getLocationAsync.bind(this)`
    `this.getDestinationAsync = this.getDestinationAsync.bind(this)`
    `this.getTravelTimeAsync = this.getTravelTimeAsync.bind(this)`
    `this.state = {`
      `currentLocation: null,`
      `destination: null,`
      `errorMessage: null, `
      `dataSource: null`
    `};`
  `}`



  `componentDidMount() {`
    `// NB below async = gamble! fix if possible. `
    `this.getDestinationAsync().then(() => {;`
      `this.getLocationAsync().then(() => {`
        `this.getTravelTimeAsync(`
          `this.state.currentCoords.lat,`
          `this.state.currentCoords.long,`
          `this.state.destinationCoords.lat,`
          `this.state.destinationCoords.long`
        `);`
      `});`
    `});`
  `}`
