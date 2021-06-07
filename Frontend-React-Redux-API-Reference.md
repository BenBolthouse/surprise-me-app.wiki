## Modules

<dl>
<dt><a href="#module_components">components</a></dt>
<dd></dd>
<dt><a href="#module_store">store</a></dt>
<dd></dd>
<dt><a href="#module_utilities">utilities</a></dt>
<dd></dd>
<dt><a href="#module_views">views</a></dt>
<dd></dd>
</dl>

<a name="module_components"></a>

## components

- [Modules](#modules)
- [components](#components)
  - [components.EmailInput(name, element, state, setState, validationAttributes, validationConstraints)](#componentsemailinputname-element-state-setstate-validationattributes-validationconstraints)
  - [components.PasswordInput(name, element, state, setState, validationAttributes, validationConstraints)](#componentspasswordinputname-element-state-setstate-validationattributes-validationconstraints)
  - [components.View(name)](#componentsviewname)
  - [components.ViewRouteMatchHandler(name, path, exact)](#componentsviewroutematchhandlername-path-exact)
- [store](#store)
  - [store.actions](#storeactions)
  - [store.configureStore](#storeconfigurestore)
  - [store.socketIoClient](#storesocketioclient)
- [utilities](#utilities)
  - [utilities.fetch](#utilitiesfetch)
  - [utilities.validationConstraints](#utilitiesvalidationconstraints)
- [views](#views)


* * *

<a name="module_components.EmailInput"></a>

### components.EmailInput(name, element, state, setState, validationAttributes, validationConstraints)
Component renders an email input with control over **validation
constraints**, **validation timing** based on event triggers, **input
event handlers and attributes**, and **conditional rendering of input
errors** based on user interaction. Component also **binds to an argued
state variable and update function** of a parent component whom is
utilizing `React.useState`.

**Kind**: static method of [<code>components</code>](#module_components)  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | Name of the view; must be uniquely named in the application scope |
| element | <code>object</code> | Element props for the input element |
| state | <code>object</code> | State object from React's `useState` hook |
| setState | <code>function</code> | State update function from React's `useState` hook |
| validationAttributes | <code>object</code> | First argument of validation.js validate function |
| validationConstraints | <code>object</code> | Second argument of validation.js validate function |


* * *

<a name="module_components.PasswordInput"></a>

### components.PasswordInput(name, element, state, setState, validationAttributes, validationConstraints)
Component renders a password input with control over **validation
constraints**, **validation timing** based on event triggers, **input
event handlers and attributes**, and **conditional rendering of input
errors** based on user interaction. Component also **binds to an argued
state variable and update function** of a parent component whom is
utilizing `React.useState`.

**Kind**: static method of [<code>components</code>](#module_components)  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | Name of the input; must be uniquely named in the application scope |
| element | <code>object</code> | Element props for the input element |
| state | <code>object</code> | State object from React's `useState` hook |
| setState | <code>function</code> | State update function from React's `useState` hook |
| validationAttributes | <code>object</code> | First argument of validation.js validate function |
| validationConstraints | <code>object</code> | Second argument of validation.js validate function |


* * *

<a name="module_components.View"></a>

### components.View(name)
Component renders an application view.

**Kind**: static method of [<code>components</code>](#module_components)  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | Name of the input; must be uniquely named in the application scope |


* * *

<a name="module_components.ViewRouteMatchHandler"></a>

### components.ViewRouteMatchHandler(name, path, exact)
Renders `components.View` with an additional HTML attribute
`br-view-match` whose value equals "match" or "no-match" based on URL
path matching.

**Kind**: static method of [<code>components</code>](#module_components)  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | Name of the view; must be uniquely named in the application scope |
| path | <code>String</code> | The URL path to match |
| exact | <code>Boolean</code> | Same as the react-dom-router's Route component prop `exact`; will only match if exact |


* * *

<a name="module_store"></a>

## store

* [store](#module_store)
    * [.actions](#module_store.actions)
    * [.configureStore](#module_store.configureStore)
    * [.socketIoClient](#module_store.socketIoClient)


* * *

<a name="module_store.actions"></a>

### store.actions
Redux actions library

**Kind**: static constant of [<code>store</code>](#module_store)  

* * *

<a name="module_store.configureStore"></a>

### store.configureStore
For app initialization; configure store with enhancers and core reducer.

**Kind**: static constant of [<code>store</code>](#module_store)  

* * *

<a name="module_store.socketIoClient"></a>

### store.socketIoClient
SocketIO configuration and events routes.

**Kind**: static constant of [<code>store</code>](#module_store)  

* * *

<a name="module_utilities"></a>

## utilities

* [utilities](#module_utilities)
    * [.fetch](#module_utilities.fetch)
    * [.validationConstraints](#module_utilities.validationConstraints)


* * *

<a name="module_utilities.fetch"></a>

### utilities.fetch
Ajax request utility using the browser's built in fetch API.

**Kind**: static constant of [<code>utilities</code>](#module_utilities)  

* * *

<a name="module_utilities.validationConstraints"></a>

### utilities.validationConstraints
Input constraints library utility for implementations of validate.js.

**Kind**: static constant of [<code>utilities</code>](#module_utilities)  

* * *

<a name="module_views"></a>

## views

* * *

