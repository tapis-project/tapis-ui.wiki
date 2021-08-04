# `tapis-ui` and `tapis-redux` Design Considerations

For the continuation of the `tapis-ui` project, conventions need to be established so that:

- The project can have more contributors
- PRs can have well defined standards for acceptance
- Downstream projects such as TACC portals or forked custom portals can be supported

CIC has the following requirements for this project:

- Continued growth to support all services and operations
- An "easy bake science gateway" milestone for Gateways conference in March (fork this project, configure your tenant, publish your own custom science gateway to GitHub pages)

## Project Organization

- `tapis-redux` provides state management (such as auth state, tenant selection and results caching). It wraps `@tapis/tapis-typescript`
- `tapis-ui` is built upon `tapis-redux` and provides UI components that abstract TAPIS objects, such as details and listings.
- `tapis-app` is the application that aggregates `tapis-ui` components into a default interface for TAPIS

### *Should the project be published as separate packages?*

Currently, `tapis-app`, `tapis-redux` and `tapis-ui` each have their own source trees so that one day they could be published as individual NPM packages and imported piecemeal. Is this realistic? Or is it more likely that downstream users will fork the project and modify it? (You can't use `tapis-ui` without `tapis-redux`, for example.)

**A: Currently, there is not demand for published packages as this would incur developer costs for users to make their own clients**

## `tapis-redux`

`tapis-redux` has top level state trees and hooks for each service. The action generators provided in service hooks generally require an input params object that contains a callback as well as a `@tapis/tapis-typescript` request object for the associated operation. For example, the `useJobs` hook's `list` call requires [`ListJobsParams`](https://github.com/tapis-project/tapis-ui/blob/fd7ddf0ceda730fd86cc424b545b732623d1a5fd/src/tapis-redux/src/jobs/useJobs.ts#L12)

### *Should we be using a state manager like tapis-redux?*

#### For

- Existing CEPv2 code uses Redux heavily
- Handling websocket events
- Message passing of notifications between different parts of the the state store
- Unified workflows (`@tapis/typescript` calls as data)

#### Against

- Redux is has a lot of boilerplate code, and we should consider generators
- This may be better handled with only react-redux rather than react-redux-saga
- Redux can be replaced with a custom React context for state sharing
- Is `tapis-redux` worth making as a separate lower level product for consumption? Or will people only use components?

### *What level of exposure or abstraction should be applied to wrapped TAPIS REST API calls?*

Currently, some services support 4 stanza responses while others support a fifth stanza `metadata`.

```
{ result, status, message, version, metadata }
```

Currently, list results are wrapped in a [`TapisListResults`](https://github.com/tapis-project/tapis-ui/blob/main/src/tapis-redux/src/types/results.ts) object that is designed to aggregate multiple listing operations and support pagination. (It should be modified to support `metadata`.) `TapisListResults` are then used to construct the state for various services.

### *What should be cached?*

Listings are an obvious candidate for caching in `tapis-redux`, but there should be an objective standard for what does and does not get stored in the reducer state. Hooks can account for some API call state, such as in [`JobDetail`](https://github.com/tapis-project/tapis-ui/blob/fd7ddf0ceda730fd86cc424b545b732623d1a5fd/src/tapis-ui/src/components/jobs/JobDetail/JobDetail.tsx#L27)

### *Is a generic `apiSaga` a good idea?*

[`apiSaga`](https://github.com/tapis-project/tapis-ui/blob/fd7ddf0ceda730fd86cc424b545b732623d1a5fd/src/tapis-redux/src/sagas/sagas.ts#L6) reduces boilerplate and standardizes a workflow for calling `@tapis/tapis-typescript` functions. However, it uses `takeEvery` for every API call and removes some of the type safety during development. A potential way of using other types of redux effects such as `takeLatest` may be to have other service functions that listen to `takeLatest` effects with their own saga listeners and then call the `apiSaga` utility function directly, using with their own parameters.

## `tapis-ui` Design Conventions

### *What is the best way to standardize UI components that share callback signatures?*

`tapis-ui` components have some standardized event callbacks:

- `onSelect` callbacks for listing objects such as [`SystemsList`](https://github.com/tapis-project/tapis-ui/blob/main/src/tapis-ui/src/components/systems/SystemList/SystemList.tsx) that return a complete API object
- API event callbacks such as `onSubmit` or `onRetrieve`
- There is not currently an `onError` callback

It may be possible to reduce boilerplate by writing a React wrapper that standardizes some of the UI workflows and states:

```
const SystemsList = ({ onList }) => {
  <TapisUIComponent dispatch={list({})} onError={onError} onApi={onList}>
    <SystemsListResult />
  </TapisUIComponent>
}
```

In this case, `TapisUIComponent` would be responsible for error states, loading messages, and `useEffect` dispatches while `SystemsListResult` would be responsible for actually rendering content.

### *Should event callbacks be responsible for unpacking TAPIS API responses?*

UI components do not currently extract result objects for their API callbacks (such as `onSubmit`). The object returned will included stanzas such as `status` and `result`, which would be useful for processing errors. However, components could also support `onError` instead and be responsible for making the correct callback.

### *How can we support Web Components as a published artifact?*

Designing Web Components that are not self contained (i.e., accept dynamic configuration and propagate events and data) is difficult, since none of these are explicitly defined standards. A generic web component wrapper should be provided that accepts attributes such as JWT and tenant address configured via an external DOM mechanism such as jQuery. Each component would also need support for propagating UI and API events via global window events.

A: **Currently, we will not plan for web components since this would incur developer time for downstream users**

## `tapis-app`

### *How should we configure tenants and auth?*

Currently, the tenant for `tapis-ui` is defined via Node environment variables configured in [webpack](https://github.com/tapis-project/tapis-ui/blob/fd7ddf0ceda730fd86cc424b545b732623d1a5fd/webpack.prod.js#L74). It may be more appropriate to elevate the configuration to the [`configureStore`](https://github.com/tapis-project/tapis-ui/blob/fd7ddf0ceda730fd86cc424b545b732623d1a5fd/src/tapis-app/src/index.tsx#L13) call in `tapis-app/index.tsx`. This has the added benefit of fulfilling one of CIC's objectives - having potential downstream users fork the project and easily deploy to GitHub pages.

### *How should we support alternative auth and configuration?*

Each component currently accepts a [`config`](https://github.com/tapis-project/tapis-ui/blob/main/src/tapis-redux/src/types/config.ts) object that is used to override the tenant configured in [`webpack.prod.js`](https://github.com/tapis-project/tapis-ui/blob/fd7ddf0ceda730fd86cc424b545b732623d1a5fd/webpack.prod.js#L74). This facilitates a "multiple auth" or "multiple tenant" style application and potential web components. An alternative way of accomplishing this is requiring components to have their own Provider wrapper with a separately configured store. Instead of:

```
<SystemList config={alternativeConfig} />
```

the client code might look like:

```
<Provider store={configureStore(alternativeConfig)}>
  <SystemList />
</Provider>
```

This may be preferable since `config` objects might become deeply passed.


