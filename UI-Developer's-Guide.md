# UI Developer's Guide

`tapis-ui` is the component library that represents TAPIS API results and objects, such as systems listings and app details. These components are used to compose `tapis-app`, which is the React client for TAPIS. This guide describes the architecture for developing UI elements.

## `tapis-ui`

`tapis-ui` components provide UI representations of the TAPIS objects and collections of objects, such as [`<FileListing>`](https://github.com/tapis-project/tapis-ui/blob/main/src/tapis-ui/components/files/FileListing/FileListing.tsx). Components that are part of `tapis-ui` should be reusable across multiple contexts. Components that are only applicable to specific UI contexts will appear in `tapis-app`. For example, the [`<SystemsNav>`](https://github.com/tapis-project/tapis-ui/tree/main/src/tapis-app/Systems/_components/SystemsNav) is a navigational component used for router navigation purposes, whereas a potential `<SystemsDropdown>` would belong to `tapis-ui`, as a selection UI for a systems. 

*`tapis-ui` components should limit concerns to providing representations of TAPIS API calls as UI building blocks, to be re-used in potentially multiple areas in the downstream `tapis-app` consumer of these components.*

### Component Wrappers

`tapis-ui` components use `tapis-hooks` to make API requests. `tapis-hooks` manages queries to TAPIS. These hooks, in addition to providing query results, also manage the loading and error states for queries. Due to the need to for a standardized way of displaying loading and error states, there are a set of [Wrapper components](https://github.com/tapis-project/tapis-ui/tree/main/src/tapis-ui/_wrappers). These provide reusable code for displaying a loading spinner or error message.

#### `QueryWrapper`

The [`QueryWrapper`](https://github.com/tapis-project/tapis-ui/blob/main/src/tapis-ui/_wrappers/QueryWrapper/QueryWrapper.tsx) component is used to wrap any component that retrieves data from TAPIS. For example, the [`AppsNav`](https://github.com/tapis-project/tapis-ui/blob/main/src/tapis-app/Apps/_components/AppsNav/AppsNav.tsx) component requires retrieval of a list of apps, which results in both loading states and possible error states. The children of the `QueryWrapper` will not be displayed if either `isLoading` is true or `error` is non-null.

#### `SubmitWrapper`

The [`SubmitWrapper`](https://github.com/tapis-project/tapis-ui/blob/main/src/tapis-ui/_wrappers/SubmitWrapper/SubmitWrapper.tsx) component is used to wrap submit buttons and display loading, error and success messages associated with mutation hooks. For example, the [`JobLauncher`](https://github.com/tapis-project/tapis-ui/blob/main/src/tapis-ui/components/jobs/JobLauncher/JobLauncher.tsx) component has a submit button. The `SubmitWrapper` around the button displays a loading spinner while loading, an error message if there are any errors, and a success message if loading is false and the error object is null. By wrapping the [`Button`](https://github.com/tapis-project/tapis-ui/blob/e689ee70749adefdb26d8d09694e91eda71975df/src/tapis-ui/components/jobs/JobLauncher/JobLauncher.tsx#L126) component, it allows the parent component to control the logic for button properties, such as whether or not the button is [`disabled`](https://github.com/tapis-project/tapis-ui/blob/e689ee70749adefdb26d8d09694e91eda71975df/src/tapis-ui/components/jobs/JobLauncher/JobLauncher.tsx#L129)

#### `Navbar` and `NavItem`

The [`Navbar` and `NavItem`](https://github.com/tapis-project/tapis-ui/blob/main/src/tapis-ui/_wrappers/Navbar/Navbar.tsx) components provide resuable code for making navigation sidebars for TAPIS listings. (Separate UI components for other listing use cases such as Dropdowns can be provided elsewhere.) An example use case is [`AppsNav`](https://github.com/tapis-project/tapis-ui/blob/main/src/tapis-app/Apps/_components/AppsNav/AppsNav.tsx). This component is a Sidebar style navigation component where each item is a TAPIS application. The [`NavItem`](https://github.com/tapis-project/tapis-ui/blob/e689ee70749adefdb26d8d09694e91eda71975df/src/tapis-app/Apps/_components/AppsNav/AppsNav.tsx#L18) component provides a standard navigation UI component for displaying each TAPIS app in this component.

## `tapis-app`

`tapis-app` is the React client for TAPIS. It uses the `tapis-ui` building blocks to provide an interface that has DOM based route navigation. This project is in early stages. Layout decisions may change as the project grows to support different types of interactions. Currently, `tapis-app` mostly provides a "read-only" interface for the Systems, Apps, Files and Jobs interfaces. As `tapis-app` gains write capabilities and new UI elements, the organization and layout are subject to change.

### Section Organization

The application's sidebar interface provides access to top-level TAPIS services. Each service's interface is stored as a [`Section`](https://github.com/tapis-project/tapis-ui/tree/react-query/src/tapis-app/Sections). Individual service Sections are strongly encouraged to follow layout consistency set by other service Sections. If the existing layouts do not suffice to represent a service's capabilities, proposals can be made to alter the standard Layout patterns. For example, as support for Files service navigation and upload/write capabilities is expanded the Layout should be revisited to support navigation breadcrumbs and toolbars.

### `<Layout>` Component

Section components should use the [`<Layout>`](https://github.com/tapis-project/tapis-ui/blob/react-query/src/tapis-app/Layout/Layout.tsx) wrapper component to provide a header, sidebar for navigation within a service and a right side detail pane for rendering the result of navigation. This component can be nested (though from a design perspective this may be revisited to provide guidelines on how much nesting is appropriate before it is better to provide a breadcrumbs based navigation approach.)

### `<Section>` Wrappers

Section components should also use [`<Section>` wrapper components](https://github.com/tapis-project/tapis-ui/blob/react-query/src/tapis-app/Sections/Section/Section.tsx). These provide reusable layout styling, for use with the `<Layout>` component. The separation of concerns between `<Section>` wrappers and `<Layout>` is that `<Layout>` provides locations for UI roles and `<Section>` provides consistent styles within those roles.

### `react-router-dom` Routing

In order to reduce the amount of custom state management in `tapis-app` sections and `tapis-ui` navigation state selections, `tapis-app` sections have been refactored to utilize built in `react-router-dom` route matching. The `Navbar` and `NavItem` components already use `react-router-dom` to highlight the current route as well as control navigation through the client.

In the case of the `Apps` section, we can [use the `useRouteMatch` hook](https://github.com/tapis-project/tapis-ui/blob/819c1e2e2bc25cad13cc9f8eee2511c032b8cb1f/src/tapis-app/Sections/Apps/Apps.tsx#L21) to receive the current path from the router, which intrinsically stores the route state. This can be used to render the components based on the current route [using a `<Switch>` component](https://github.com/tapis-project/tapis-ui/blob/819c1e2e2bc25cad13cc9f8eee2511c032b8cb1f/src/tapis-app/Sections/Apps/Apps.tsx#L36). To determine the correct component to render, we use [`<Route>` component pattern matching](https://github.com/tapis-project/tapis-ui/blob/6872749e6061cc19508ab54b208794bace671cd3/src/tapis-app/Sections/Apps/Apps.tsx#L48).