# Unleash the power of redux

## Description
Redux is a state management library for JavaScript applications. It helps in managing the application state and making it predictable, consistent, and easy to test. Redux can be used with any JavaScript library or framework like React, Angular, or Vue.

Here are some key points about Redux:

### Predictable state container: 
Redux provides a centralized store to manage the state of an application. The state is stored in an object tree within the store, making it easy to access and update.

### Actions:
Actions are plain JavaScript objects that describe what happened in the application. They are the only way to modify the state in Redux. Actions are dispatched to the reducers.

### Reducers:
Reducers are pure functions that specify how the state tree is transformed by actions. They take the current state and an action as input and return a new state. Reducers are responsible for updating the state in response to dispatched actions.

### Store:
The store holds the application state and provides methods to access, update, and subscribe to the state. It is the single source of truth for the application state in Redux.

### Immutable state:
In Redux, the state is immutable, meaning it cannot be directly modified. Instead, reducers create a new state object based on the previous state and the dispatched action. This immutability ensures that the state changes are predictable and easily traceable.

### Middleware:
Redux allows the use of middleware to enhance its functionality. Middleware sits between the dispatching of an action and the moment it reaches the reducer, allowing for additional logic, side effects, or asynchronous operations to be performed.

**By following these principles, Redux provides a reliable and consistent way to manage the state of JavaScript applications. It helps in avoiding common pitfalls and simplifies the management of complex application states.**

Sources:

* [freecodecamp.org](https://www.freecodecamp.org/news/what-is-redux-store-actions-reducers-explained/)

* [educba.com](https://www.educba.com/what-is-redux/)

* [redux.js.org](https://redux.js.org/tutorials/fundamentals/part-1-overview)

* [careerfoundry.com](https://careerfoundry.com/en/blog/web-development/what-is-redux/)

* [blog.logrocket.com](https://blog.logrocket.com/understanding-redux-tutorial-examples/)

## Unleash the power: redux dev tools
![reduxdevtool](https://github.com/AdrianWeaver/transcendence/assets/26166413/7217cc0f-3248-4ecc-afed-fd7d141c4062)

Redux DevTools for debugging application's state changes.


The extension provides power-ups for your Redux development workflow. Apart from Redux, it can be used with any other architectures which handle the state.


This is an open source project.

[You can add this extension to your browser](https://chrome.google.com/webstore/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd) 