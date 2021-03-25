
### Analysis of [karlvr/react-redux-typescript-swagger-api-pattern](https://github.com/karlvr/react-redux-typescript-swagger-api-pattern)

This project demonstrates a pattern for automatic type and request generation of TypeScript types and API calls for the PetStore swagger spec. A few observations:

- The project automatically generates a package in `gen/api`, which is then imported into the main source code
- The generated source creates async/await based functions that run a request with parameters and headers specified by the OpenAPI spec
- The generated source is then included as a module in the main react-redux-saga based application, which has access to strong types tied to API utility functions, but must still implement saga code by the old fashioned way

First glance takeaways:

- We could leverage this pattern (which uses `@openapitools/openapi-generator-cli`) to generate the base types and API calls for TAPIS and spin it off as a separate lower level repository `tapis-api` that can be consumed by any framework
- The generated api calls could then be wrapped by `tapis-redux` middleware, replacing the generic `tapisFetch` utility function with calls to the external automatically generated `tapis-api` package
- The generator, while useful for generating the types, does not automatically buy us well defined hooks and components. It simply resolves the type and API call generation on our behalf.

Experimental Results:

- openapi-generator-cli, despite being a node package, requires a java virtual machine to be installed
- Upon trying to consume the TAPIS OpenAPI spec, it generates the following errors:

```
src/apis/index.ts:4:1 - error TS2308: Module './LdapsApi' has already exported a member named 'CreateLdapRequest'. Consider explicitly re-exporting to resolve the ambiguity.

4 export * from './TenantsApi';
  ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


src/apis/index.ts:4:1 - error TS2308: Module './LdapsApi' has already exported a member named 'DeleteLdapRequest'. Consider explicitly re-exporting to resolve the ambiguity.

4 export * from './TenantsApi';
  ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


src/apis/index.ts:4:1 - error TS2308: Module './LdapsApi' has already exported a member named 'GetLdapRequest'. Consider explicitly re-exporting to resolve the ambiguity.

4 export * from './TenantsApi';
  ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


src/apis/index.ts:4:1 - error TS2308: Module './LdapsApi' has already exported a member named 'ListLdapsRequest'. Consider explicitly re-exporting to resolve the ambiguity.

4 export * from './TenantsApi';
  ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


src/apis/index.ts:4:1 - error TS2308: Module './OwnersApi' has already exported a member named 'CreateOwnerRequest'. Consider explicitly re-exporting to resolve the ambiguity.

4 export * from './TenantsApi';
  ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


src/apis/index.ts:4:1 - error TS2308: Module './OwnersApi' has already exported a member named 'DeleteOwnerRequest'. Consider explicitly re-exporting to resolve the ambiguity.

4 export * from './TenantsApi';
  ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


src/apis/index.ts:4:1 - error TS2308: Module './OwnersApi' has already exported a member named 'GetOwnerRequest'. Consider explicitly re-exporting to resolve the ambiguity.

4 export * from './TenantsApi';
  ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


src/apis/index.ts:4:1 - error TS2308: Module './OwnersApi' has already exported a member named 'ListOwnersRequest'. Consider explicitly re-exporting to resolve the ambiguity.

4 export * from './TenantsApi';
  ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
```