# Overview
Redux is a Javascript library to manage application states. It is primarily used together with React or Angular to build user interfaces.
# Knowledge Bullet Points
* Applications have **_States_**, represented by various format. Instead of using Setters to change app state, we use an JavaScript object called **_Actions_** for better tracking of changes. To tie States and Actions together, we write a function called **_Reducer_**. It takes state and action as parameter, and returns the next state of the application.
* Three Principles
   - **Single source of truth**: The state of your whole application is stored in an object tree within a single store.
   - **State is read-only**: The only way to change the state is to emit an action, an object describing what happened.
   - **Changes are made with pure functions**: To specify how the state tree is modified by actions, we write pure Reducers.