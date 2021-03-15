# Authentication and Token Management

This page contains discussion for managing authentications and tokens. The issues that we must solve include:
- How to propagate JWTs and tenant URLs in a fashion that requires the least burden on clients built with `tapis-ui` and `tapis-redux`
- How to provide a consistent approach between a React `tapis-redux` store style service versus a possible Angular client
- How to provide minimal side effects that result in unpredictable state for downstream clients

## UI login notifications

There are two ways that we can provide authentication state.

### `tapis-redux` Hooks

`tapis-redux` stores authentication token in its internal state, and provides an authentication hook that allows clients components to re-render if the authentication state changes. React only developers would likely The `useLogin` (to be renamed) hook can provide the current authentication state for the redux store. No notification is required because any components rendering using the `tapis-redux` store will share this information and UI re-renders automatically.

```
const { user } = useLogin();

if (user) {
  return <Systems />
} else {
  return <Login />
}
```

### `<Login />` component provides callback

A webcomponent approach (such as in a JupyterLab extension) where objects that are outside of a shared `tapis-redux` component store might require a callback to notify of events. Usage might be:

```
const authCallback = (user) => {
  if (!user) {
    console.log("Logged out.");
  } else {
    console.log(`Logged in as ${user.username} with token ${user.token}`);
  }
}

return <Login callback={authCallback} />
```

The callback could then propagate any necessary information to external components or other providers. 

## How should the token and other information propagate to other components?

This raises some questions about how do other components consume tokens for use in API calls. The following are proposals. One or more may be adopted.

### All components can receive tokens and other global settings as parameters

A webcomponent approach for components that do not share state may be to have each component receive necessary parameters.

```
<Login authenticator={authenticator} />
<Systems token={token} base_url={base_url} />
```

Pros:
- This makes components re-usable across a variety of different clients (JupyterLabs vs React applications)
- Components could possibly be used in a fashion that allows for simultaneous display given different parameters

Cons:
- This is an anti-pattern for React since this information could potentially be subject to deep passing. (One parent component passes information down many layers).
- Components are subject to a lot of boilerplate code to receive and potentially dispatch this information. (Could explore mixins)
- These should be optional parameters, but we need error handling if no information is available

### `tapis-redux` store saves token

Calls could be completely transparent to clients of `tapis-redux`. If a user performs a call, it should use the last known token.

```
const { listing } = useSystems();
useEffect(() => dispatch(listing()));
```

Pros:
- Simple for React application developers

Cons:
- Doesn't work with webcomponents and other non-shared redux store implementations
- Requires consistent error implementations. What happens if someone performs a listing and there is no auth token? Does the API return an error that we propagate? Does `tapis-redux` return a client side error?

### `tapis-redux` accepts login information through optional generators

```
Systems.js:

const { listing } = useSystems({ token, base_url });
useEffect(() => dispatch(listing()));
```

```
<Systems token={token} base_url={base_url} />
```

This **may** be possible to do with a Javascript closure, but needs more research

Pros:
- Hybrid approach that could satisfy both a webcomponent approach and a React approach to components

Cons:
- Need to have very consistent heuristics of fallback order. (Use provided object first, but provide fallback to store-wide values if none are available.)
- How do we resolve missing information?
- How do we resolve any side effects that might occur if states change?