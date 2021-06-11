# `tapis-redux`

The `tapis-redux` subdirectory (which may later become its own npm package) contains the a React/Redux/Saga store that wraps calls to the TAPIS API via the `@tapis/tapis-typescript` NPM package. The primary goals of this component are to:

- Provide a Redux store that manages authentication state and caches the result of certain operations such as listings from various services
- Expose data and operations via React hooks, to be used by `tapis-ui` components
- Unify workflows for calling `@tapis/tapis-typescript` API wrapper functions

## Usage

Each API has its own React hook. As an example, we will look at the `useSystems` hook, used in the [`Systems` tapis-ui component](https://github.com/tapis-project/tapis-ui/blob/task/TUI-47--redux-fileoperationsapi/src/tapis-ui/src/components/Systems/Systems.tsx)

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

`tapis-redux` uses `redux-saga` to manage workflows. Generally speaking, each operation such as `list` in `useSystems` is a dispatch to a main [`apiSaga`](https://github.com/tapis-project/tapis-ui/blob/task/TUI-47--redux-fileoperationsapi/src/tapis-redux/src/sagas/sagas.ts) that manages the API call workflow. Briefly, the steps are the workflow are:

- Notify other reducers that the call has begun
- Resolve optional configurations for the tenant Base URL and JWT access token
- Instantiate and configure the `@tapis/tapis-typescript` module and API required to make the call
- Make the actual function call with provided arguments and notify other reducers of the result
- Activate any optional callbacks

### Activating `apiSaga`

Any dispatch generators in the service hooks are actually wrappers that generate dispatches for `apiSaga`, with payloads that specify which function to run and what additional messages must be generated. The following code is used to dispatch an action to `apiSaga`:

- The [`apiCall`](https://github.com/tapis-project/tapis-ui/blob/0ddde75fa8938ed2e870d623bb07adce46112016/src/tapis-redux/src/sagas/actions.ts#L4) action generator is used. It is a convenience function for wrapping the call to `apiSaga`
- The payload type for this action is specified as the [`ApiSagaPayload<T>`](https://github.com/tapis-project/tapis-ui/blob/0ddde75fa8938ed2e870d623bb07adce46112016/src/tapis-redux/src/sagas/types.ts#L26) generic type, where `T` is the return type of the `@tapis/tapis-typescript` function being wrapped
- `apiSaga` currently does not have its own reducer. While it executes, it issues any further dispatches required for other reducers by using provided action generators.