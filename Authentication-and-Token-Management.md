**WIP**

# Authentication and Token Management

TAPIS authentication in `tapis-ui` are implemented by the `Login` component and the `useAuthentication` hook in the `tapis-redux` middleware. This document describes how these components can be consumed by clients written purely in React or by Web Component based frameworks.

## The `Login` component

The [`Login`](https://github.com/tapis-project/tapis-ui/blob/react-tapis-helloworld/client/src/components/Login/Login.js) component displays a username and password form. Upon clicking *Submit* the component will perform a login, using the [`useAuthenticator`](https://github.com/tapis-project/tapis-ui/blob/react-tapis-helloworld/client/src/tapis-redux/authenticator/useAuthenticator.js) hook's [`login` function](https://github.com/tapis-project/tapis-ui/blob/9fa4c9f403fc50c2e9a6d520b19c41cd1fa8e744/client/src/tapis-redux/authenticator/useAuthenticator.js#L10).

### React clients: retrieving the user's token via hook

Upon successful login, the user's `access_token` object will be stored internally in `tapis-redux`. It may be retrieved via the `useAuthenticator` hook's `token` state. [(An example can be seen inside `Login.js`)](https://github.com/tapis-project/tapis-ui/blob/9fa4c9f403fc50c2e9a6d520b19c41cd1fa8e744/client/src/components/Login/Login.js#L10). This is useful in React clients that need to conditionally display something based on whether or not the `tapis-redux` state possesses a token. In a pure React client that uses `tapis-redux` middleware across all of its components, there is no need to propagate the `token` state. **Any further TAPIS calls will use the value stored in `token` by default.**

### Web Component clients: propagating the token to an external state manager

Web Components built on top of `tapis-ui` components will likely not have access to the internal `tapis-redux` middleware, and these components will not be able to share a single `tapis-redux` state. The `token` state object is instead propagated by callback. By setting the `onApi` property of the `Login` component, a consumer of the `Login` component can receive a callback whenever the `tapis-redux` middleware's `token` state changes either due to login, logout or errors.

An example of this is available in [`App.js`](https://github.com/tapis-project/tapis-ui/blob/react-tapis-helloworld/client/src/components/App/App.js). *Note: This application is written in React and could use the `useAuthenticator` hook, but is a demonstration of how a consumer that does not have access to `tapis-redux` can receive state messages.* The [`authCallback`](https://github.com/tapis-project/tapis-ui/blob/9fa4c9f403fc50c2e9a6d520b19c41cd1fa8e744/client/src/components/App/App.js#L9) function receives the result of any changes to the `tapis-redux` middleware's `token` state. The value can be:

- An `access_token` object
- A `null` value if the user logs out
- An `Error` instance if an error occurred

This callback is passed as the [`onApi` property of the `Login` component`](https://github.com/tapis-project/tapis-ui/blob/9fa4c9f403fc50c2e9a6d520b19c41cd1fa8e744/client/src/components/App/App.js#L43).

## Passing alternative token and tenant configurations to `tapis-ui` components

For Web Component based uses of `tapis-ui`, it is possible to pass configuration information to components. This includes:

- An `access_token` object, such as one received from the `tapis-redux` middleware
- A custom tenant URL
- An custom authenticator URL

`App.js` demonstrates how to create a [`config`](https://github.com/tapis-project/tapis-ui/blob/73b912f2812c9fa3ffb1ed66bae98c4d8eb3c7a8/client/src/components/App/App.js#L32). This object can be passed to `tapis-ui` components as the `config` property. An example can be seen in the use of the [`Systems` component in `App.js`](https://github.com/tapis-project/tapis-ui/blob/73b912f2812c9fa3ffb1ed66bae98c4d8eb3c7a8/client/src/components/App/App.js#L42).

## `config` fallback strategy

(Please comment here)

Passing a `config` overrides the use of `tapis-redux` middleware's `token` state and tenant configuration. In the case of any falsy value in the `config` object, the internal `tapis-redux` state and configuration are used. This means:
- In the case of a `null` value for the `token` property in `config`, the `tapis-redux` middleware's `token` state is used
- If `null` is passed for the `token` via `config` but `tapis-redux` middleware is currently logged in, the `token` state is used. (This could be bad, because we can't log out? Needs work.)
- If falsy values are passed for `tenant` and `authenticator`, `tapis-redux` will fall back upon its URLs configured via webpack.

*We may wish to change this to state that if `config` does not possess these properties, the fallbacks are used*.