# Basic concepts of REACT

- There are two types of components: **Functional** and **Class(Non-Functional)** Functional components are stateless, class-defined components are stateful.
- **_props_** is the passed-in value from upstream, **_state_** is locally maintained by the component itself.
- Update states correctly. There are three things to remember:<br>
    1. **DO NOT** update state directly. Always use **"setState()"** method.
    2. **State updates can be asynchronous**. If you want to update specific state value based on previous value, use the previous value in your call back function. See example code below<br>
    ```
    this.setState((prevState, props) => ({
      counter: prevState.counter + props.increment
    }));
    ```
    3. **States updates are merged**. When you call setState(), React merges the object you provide into the current state.
- **The data flows down**. Neither parent nor child components should know or care whether a certain component is stateful or stateless
- When writing lists in JSX, you need to specify a unique key for each list element. **Remember that keys only make sense in the context of the surrounding array.(elements inside the map() call need keys.)**