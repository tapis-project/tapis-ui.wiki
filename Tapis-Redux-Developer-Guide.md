# `tapis-redux` Developer Guide

The `tapis-redux` subdirectory (which may later become its own npm package) contains the a React/Redux/Saga store that wraps calls to the TAPIS API via the `@tapis/tapis-typescript` NPM package. The primary goals of this component are to:

- Provide a Redux store that manages authentication state and caches the result of certain operations such as listings from various services
- Expose data and operations via React hooks, to be used by `tapis-ui` components
- Unify workflows for calling `@tapis/tapis-typescript` API wrapper functions

## Usage

Each API has its own React hook. As an example, we will look at the `useSystems` hook, used in the [`SystemList` tapis-ui component](https://github.com/tapis-project/tapis-ui/blob/main/src/tapis-ui/src/components/systems/SystemList/SystemList.tsx)

```
// Get a dispatcher from react-redux
const dispatch = useDispatch();

// Pass an optional configuration to useSystems and get the 
// systems definition object and the list action generator
const { systems, list } = useSystems(config);

useEffect(() => {
  // Dispatch a list action, with an optional callback function
  dispatch(list(onList));
}, [dispatch]);

// Because systems is a hook, its results will be updated automatically
// and cause re-renders, according to the React hooks lifecycle
const definitions: Array<TapisSystem> = systems.results;
```

### Conventions

The following conventions apply to all service hooks:

- Each service is named in the form *`useService`*.
- The hook can be called with an optional `config` that specifies a tenant base URL and/or a JWT access token
- The returned object generally will expose some state object that contains cached data that is automatically updated with the `useSelector` react-redux hook
- The returned object also will include some functions that can be used to generate action dispatches to perform API operations
- Action dispatches can include optional callback functions that are run with the resulting data

## Implementation

`tapis-redux` uses `redux-saga` to manage workflows. Generally speaking, each operation such as `list` in `useSystems` is a dispatch to the main [`apiSaga`](https://github.com/tapis-project/tapis-ui/blob/fd7ddf0ceda730fd86cc424b545b732623d1a5fd/src/tapis-redux/src/systems/actions.ts#L40) that manages the API call workflow. Briefly, the steps in the workflow are:

- Put the result of the [`onRequest`](https://github.com/tapis-project/tapis-ui/blob/fd7ddf0ceda730fd86cc424b545b732623d1a5fd/src/tapis-redux/src/sagas/types.ts#L48) event generator
- Resolve optional configurations for the tenant Base URL and JWT access token
- Instantiate and configure the `@tapis/tapis-typescript` module and API required to make the call
- Make the actual function call with provided arguments and notify other reducers of the result
- Put the result of the [`onSuccess`](https://github.com/tapis-project/tapis-ui/blob/fd7ddf0ceda730fd86cc424b545b732623d1a5fd/src/tapis-redux/src/sagas/types.ts#L54) generator
- In the event of a failure, [attempt to decode a json failure result](https://github.com/tapis-project/tapis-ui/blob/fd7ddf0ceda730fd86cc424b545b732623d1a5fd/src/tapis-redux/src/sagas/sagas.ts#L52) and then put the result of the [`onFailure`](https://github.com/tapis-project/tapis-ui/blob/fd7ddf0ceda730fd86cc424b545b732623d1a5fd/src/tapis-redux/src/sagas/types.ts#L60) event generator

### Activating `apiSaga`

Any dispatch generators in the service hooks are actually wrappers that generate dispatches for `apiSaga`, with payloads that specify which function to run and what additional messages must be generated. The following code is used to dispatch an action to `apiSaga`:

- The [`apiCall`](https://github.com/tapis-project/tapis-ui/blob/fd7ddf0ceda730fd86cc424b545b732623d1a5fd/src/tapis-redux/src/sagas/actions.ts#L4) action generator is used. It is a convenience function for wrapping the call to `apiSaga`
- The payload type for this action is specified as the [`ApiSagaPayload<T>`](https://github.com/tapis-project/tapis-ui/blob/0ddde75fa8938ed2e870d623bb07adce46112016/src/tapis-redux/src/sagas/types.ts#L26) generic type, where `T` is the return type of the `@tapis/tapis-typescript` function being wrapped
- `apiSaga` currently does not have its own reducer. While it executes, it issues any further dispatches required for other reducers by using provided action generators.
- `onRequest`, `onSuccess` and `onFailure` action generators may be specified, and they follow the REQUEST, SUCCESS and FAILURE lifecycle pattern for sagas

### A case example with [`useFiles'](https://github.com/tapis-project/tapis-ui/blob/main/src/tapis-redux/src/files/useFiles.ts)

#### [`useFiles`](https://github.com/tapis-project/tapis-ui/blob/main/src/tapis-redux/src/files/useFiles.ts) 

The service hook returns wrapped action generators. This allows a configuration to be specified when instantiating `useFiles` and then subsequently embedded in all functions. The `list` function here is a wrapper of [`listFiles` in `@tapis/tapis-typescript-files`](https://github.com/tapis-project/tapis-typescript/blob/009b82b0d30bae418834b76da3e05551b7f05bfc/gen/files/src/apis/FileOperationsApi.ts#L134). In the case of file listings, we also want the reducer to cache the listing results. (More on the reducer later.)

In the case of the `list` function returned by the [`useFiles.ts`](https://github.com/tapis-project/tapis-ui/blob/0ddde75fa8938ed2e870d623bb07adce46112016/src/tapis-redux/src/files/useFiles.ts#L15) hook, the function that is returned is a wrapper of [`list` in `actions.ts`](https://github.com/tapis-project/tapis-ui/blob/0ddde75fa8938ed2e870d623bb07adce46112016/src/tapis-redux/src/files/actions.ts#L15), which is the action generator.

*Functions exposed by the service hook should wrap action generators in `actions.ts`*

#### [`actions.ts`](https://github.com/tapis-project/tapis-ui/blob/main/src/tapis-redux/src/files/actions.ts)

The `list` action generator in `actions.ts` creates a `TAPIS_REDUX_API_REQUEST` action, using the [`apiCall`](https://github.com/tapis-project/tapis-ui/blob/0ddde75fa8938ed2e870d623bb07adce46112016/src/tapis-redux/src/sagas/actions.ts#L4) wrapper function. The parameter of the `apiCall` function is a payload.

First, [`list` creates a request object](https://github.com/tapis-project/tapis-ui/blob/0ddde75fa8938ed2e870d623bb07adce46112016/src/tapis-redux/src/files/actions.ts#L19). APIs in `@tapis/tapis-typescript` all require some type of object that carries the request parameters. Some functions may require additional parameters. These will be included in the [payload's `args` array](https://github.com/tapis-project/tapis-ui/blob/0ddde75fa8938ed2e870d623bb07adce46112016/src/tapis-redux/src/files/actions.ts#L73), which is an in-order list of arguments to pass to the `@tapis/tapis-typescript` function.

Next, `list` defines [`onRequest`, `onSuccess` and `onFailure` callbacks](https://github.com/tapis-project/tapis-ui/blob/0ddde75fa8938ed2e870d623bb07adce46112016/src/tapis-redux/src/files/actions.ts#L26). These callback functions should return an [`Action`](https://github.com/tapis-project/tapis-ui/blob/0ddde75fa8938ed2e870d623bb07adce46112016/src/tapis-redux/src/sagas/types.ts#L15), and will be used to generate dispatches. In this case, the actions that are generated will be received by the [`files` reducer](https://github.com/tapis-project/tapis-ui/blob/0ddde75fa8938ed2e870d623bb07adce46112016/src/tapis-redux/src/files/reducer.ts#L67). Notice that they carry payloads that include additional information that would not otherwise be handled by `apiSaga`.

Finally, the [`apiCall` generic function is called](https://github.com/tapis-project/tapis-ui/blob/0ddde75fa8938ed2e870d623bb07adce46112016/src/tapis-redux/src/files/actions.ts#L64) to both specify the return type and generate the required action. The `@tapis/tapis-typescript` function must be specified in the payload by [`module`](https://github.com/tapis-project/tapis-ui/blob/0ddde75fa8938ed2e870d623bb07adce46112016/src/tapis-redux/src/files/actions.ts#L70), [`api`](https://github.com/tapis-project/tapis-ui/blob/0ddde75fa8938ed2e870d623bb07adce46112016/src/tapis-redux/src/files/actions.ts#L71), [`func`](https://github.com/tapis-project/tapis-ui/blob/0ddde75fa8938ed2e870d623bb07adce46112016/src/tapis-redux/src/files/actions.ts#L72) for the **function in the API prototype**, and an array of [`args`](https://github.com/tapis-project/tapis-ui/blob/0ddde75fa8938ed2e870d623bb07adce46112016/src/tapis-redux/src/files/actions.ts#L73).

When the `useFiles list` action generator is called by the client, they are really calling wrappers that ultimately produce a `TAPIS_REDUX_API_REQUEST` action with this payload.

*Services do not have their own saga, instead sharing `apiSaga` for a standard workflow*

#### [`reducer.ts`](https://github.com/tapis-project/tapis-ui/blob/0ddde75fa8938ed2e870d623bb07adce46112016/src/tapis-redux/src/files/reducer.ts)

The [`files` reducer](https://github.com/tapis-project/tapis-ui/blob/0ddde75fa8938ed2e870d623bb07adce46112016/src/tapis-redux/src/files/reducer.ts#L67) is the recipient of actions generated by the [`onRequest`, `onSuccess` and `onFailure`](https://github.com/tapis-project/tapis-ui/blob/0ddde75fa8938ed2e870d623bb07adce46112016/src/tapis-redux/src/files/actions.ts#L26) action generator callbacks. Here, it processes the payloads and updates any required state. In this case, file listings are cached by `systemId` and `path` and use the [`TapisListResults<T>` generic type and utility functions](https://github.com/tapis-project/tapis-ui/blob/main/src/tapis-redux/src/types/results.ts) to manage operations such as repeated listings that accomplish paginated or infinite scroll displays.

#### [`selectors.ts`](https://github.com/tapis-project/tapis-ui/blob/main/src/tapis-redux/src/files/selectors.ts)

This file contains the [`getListing`](https://github.com/tapis-project/tapis-ui/blob/0ddde75fa8938ed2e870d623bb07adce46112016/src/tapis-redux/src/files/selectors.ts#L10) closure. `getListing` is a function that generates a state selector for the `useSelector` react-redux hook. This prevents the client from needing to know about the state structure of the `files` reducer and is a convenient way for them to retrieve a cached listing. They can [pass a call to `getListing` to their own `useSelector` hook](https://github.com/tapis-project/tapis-ui/blob/0ddde75fa8938ed2e870d623bb07adce46112016/src/tapis-ui/src/components/files/FileListing/FileListing.tsx#L47).

#### [`actionTypes.ts`](https://github.com/tapis-project/tapis-ui/blob/main/src/tapis-redux/src/files/actionTypes.ts)

As a convention in react-redux, actions are specified via unique string constants. Each action also has `REQUEST`, `SUCCESS` and `FAILURE` lifecycle states. In TypeScript, these are used to further identify the specific action typing at compile time. It is important that actions follow the naming convention `TAPIS_<SERVICE>_<OPERATION>_<LIFECYCLE>`.

#### [`types.ts`](https://github.com/tapis-project/tapis-ui/blob/main/src/tapis-redux/src/files/types.ts)

The `types.ts` file specifies interface and type definitions for the service. They are important for compile time validation of code and prevent developers of client applications such as `tapis-ui` and `tapis-app` from making mistakes that would otherwise result in runtime errors. (That is the whole point of TypeScript.) In this project, `types.ts` generally contain the following:

- A type for the redux store's reducer state ([`FilesReducerState`](https://github.com/tapis-project/tapis-ui/blob/0ddde75fa8938ed2e870d623bb07adce46112016/src/tapis-redux/src/files/types.ts#L15))
- Types for operation callbacks ([`FileListingCallback`](https://github.com/tapis-project/tapis-ui/blob/0ddde75fa8938ed2e870d623bb07adce46112016/src/tapis-redux/src/files/types.ts#L19))
- [Interfaces](https://github.com/tapis-project/tapis-ui/blob/0ddde75fa8938ed2e870d623bb07adce46112016/src/tapis-redux/src/files/types.ts#L21) for action payloads
- Types for [actions](https://github.com/tapis-project/tapis-ui/blob/0ddde75fa8938ed2e870d623bb07adce46112016/src/tapis-redux/src/files/types.ts#L44)
- A union type for all actions that comprise the lifecycle for any given API operation [`FileListingActions`](https://github.com/tapis-project/tapis-ui/blob/0ddde75fa8938ed2e870d623bb07adce46112016/src/tapis-redux/src/files/types.ts#L59)

*While adding type annotations is not necessary for compilation, it is a developer best practice. PRs to this repo must have annotations before they are merged.*

#### [`files.fixtures.ts`](https://github.com/tapis-project/tapis-ui/blob/main/fixtures/files.fixtures.ts)

The [`fixtures`](https://github.com/tapis-project/tapis-ui/blob/main/fixtures/files.fixtures.ts) directory at the root of this repo contains fixtures that should be usable by `tapis-redux`, `tapis-ui` and `tapis-app` during unit testing. They should contain:

- Return objects from `@tapis/tapis-typescript` ([`fileInfo`](https://github.com/tapis-project/tapis-ui/blob/0ddde75fa8938ed2e870d623bb07adce46112016/fixtures/files.fixtures.ts#L5))
- Sample reducer states of various services ([`filesStore`])(https://github.com/tapis-project/tapis-ui/blob/0ddde75fa8938ed2e870d623bb07adce46112016/fixtures/files.fixtures.ts#L12)

#### [`reducer.test.ts`](https://github.com/tapis-project/tapis-ui/blob/main/src/tapis-redux/__tests__/files/reducer.test.ts)

The [`__tests__`](https://github.com/tapis-project/tapis-ui/tree/main/src/tapis-redux/__tests__) directory in `tapis-redux` should have tests for the reducers. It is important to test the reducer for each service if any API calls will result in changes to the reducer state. These tests should use the fixtures specified earlier.

## Service Organization

### Combined Reducer State

The top level of each service should have one state object and one reducer. Here is the [`jobs` state and reducer](https://github.com/tapis-project/tapis-ui/blob/main/src/tapis-redux/src/jobs/reducer.ts). Note the following:

- [Job listings](https://github.com/tapis-project/tapis-ui/blob/fd7ddf0ceda730fd86cc424b545b732623d1a5fd/src/tapis-redux/src/jobs/reducer.ts#L10) are cached in the state
- [Job submission](https://github.com/tapis-project/tapis-ui/blob/fd7ddf0ceda730fd86cc424b545b732623d1a5fd/src/tapis-redux/src/jobs/reducer.ts#L11) state is also tracked in the service state, but only because we intend for one job submission at a time.
- Job detail retrieval does *not* have to be tracked as part of the state, because a `tapis-ui` component for a job detail can track its own loading state via hooks

### Multiple Operations

As `tapis-redux` grows to support collections of operations for services, they should be organized into subdirectories that group the concerns for each operation and separate them from other operations in the same service. A prime example of this is the [`jobs`](https://github.com/tapis-project/tapis-ui/tree/main/src/tapis-redux/src/jobs) service:

- Each operation such as [`list`](https://github.com/tapis-project/tapis-ui/tree/main/src/tapis-redux/src/jobs/list) has its own folder
- The [`jobs` reducer](https://github.com/tapis-project/tapis-ui/blob/fd7ddf0ceda730fd86cc424b545b732623d1a5fd/src/tapis-redux/src/jobs/reducer.ts#L20) aggregates all of the reducers from individual operations
- The top level [`useJobs`](https://github.com/tapis-project/tapis-ui/blob/fd7ddf0ceda730fd86cc424b545b732623d1a5fd/src/tapis-redux/src/jobs/useJobs.ts#L32) hook exposes the operations
