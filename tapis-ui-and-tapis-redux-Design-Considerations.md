# `tapis-ui` and `tapis-redux` Design Considerations

This is an article to list design decisions that should be made after PEARC

## `tapis-redux`

### Should we be using a state manager like tapis-redux? 

#### For

- Existing CEPv2 code uses Redux heavily
- Handling websocket events
- Message passing of notifications between different parts of the the state store
- Unified workflows (`@tapis/typescript` calls as data)

#### Against

- Redux is very complicated and copy pasting boilerplate code results in errors that are difficult to detect
- In designing UI components, much of the state can be moved to the individual components
- This may be better handled with only react-redux rather than react-redux-saga
- Redux can be replaced with a custom React context for state sharing
- Is `tapis-redux` worth making as a separate lower level product for consumption? Or will people only use components?

### Message Structure

Currently, some services support 4 stanza responses, others support 5 stanza responses

```
{ result, status, message, version, metadata }
```

How should we support these? Metadata could be important for managing state such as pagination. Do we store the entire 5 stanza response? Do we reduce it? Currently, these responses are reduced simply because there is not consistency between services. (Some are 4 stanza responses, some include metadata stanza.)

## `tapis-ui`

### Design Convention

In a redesign of `tapis-ui`, we should arrive at a convention for all components such as common properties like `config` and callbacks.

### Callbacks

We have a number of event callback properties such as `onSubmit` or `onList` in `tapis-ui`. What should be returned? The result object (such as a `Jobs.Job`) or the entire response with all stanzas (such as a `Jobs.RespJobSubmit`)? In theory, `tapis-ui` components should provide abstraction to the clients but then how are errors passed up? `onError` callback property for all?

### Deep passing and nested objects

Several properties are prone to deep passing such as `config`. In the case of `JobLauncher` which wraps `JobForm` and `JobSubmit`, `config` and `request` are deeply passed since `JobLauncher` in theory could be the only component used by a client which does not care about exposing `JobSubmit` independently. How should these be resolved?


