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

