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

* [components](#module_components)
    * [.EmailInput(name, element, state, setState, validationAttributes, validationConstraints, showErrorsIcon, hideErrorsIcon)](#module_components.EmailInput)
    * [.PasswordInput(name, element, state, setState, validationAttributes, validationConstraints, showErrorsIcon, hideErrorsIcon)](#module_components.PasswordInput)
    * [.View(name)](#module_components.View)
    * [.ViewRouteMatchHandler(name, path, exact)](#module_components.ViewRouteMatchHandler)


* * *

<a name="module_components.EmailInput"></a>

### components.EmailInput(name, element, state, setState, validationAttributes, validationConstraints, showErrorsIcon, hideErrorsIcon)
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
| showErrorsIcon | <code>React.Component</code> | Icon displayed when errors are present |
| hideErrorsIcon | <code>React.Component</code> | Icon displayed when errors are visible |


* * *

<a name="module_components.PasswordInput"></a>

### components.PasswordInput(name, element, state, setState, validationAttributes, validationConstraints, showErrorsIcon, hideErrorsIcon)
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
| showErrorsIcon | <code>React.Component</code> | Icon displayed when errors are present |
| hideErrorsIcon | <code>React.Component</code> | Icon displayed when errors are visible |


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
    * [.socketIoClient](#module_store.socketIoClient)


* * *

<a name="module_store.actions"></a>

### store.actions
Redux actions library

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
    * [.validationConstraints](#module_utilities.validationConstraints)
    * [.post()](#module_utilities.post) ⇒ <code>object</code>
    * [.get()](#module_utilities.get) ⇒ <code>object</code>
    * [.patch()](#module_utilities.patch) ⇒ <code>object</code>
    * [.destroy()](#module_utilities.destroy) ⇒ <code>object</code>
    * [.fetch()](#module_utilities.fetch) ⇒ <code>object</code>


* * *

<a name="module_utilities.validationConstraints"></a>

### utilities.validationConstraints
Input constraints library utility for implementations of validate.js.

**Kind**: static constant of [<code>utilities</code>](#module_utilities)

* * *

<a name="module_utilities.post"></a>

### utilities.post() ⇒ <code>object</code>
Convenience function invokes `utilities.fetch({..., method: "POST"})`.

**Kind**: static method of [<code>utilities</code>](#module_utilities)
**Returns**: <code>object</code> - Data and http status code as object `{ data, status }`

* * *

<a name="module_utilities.get"></a>

### utilities.get() ⇒ <code>object</code>
Convenience function invokes `utilities.fetch({..., method: "GET"})`.

**Kind**: static method of [<code>utilities</code>](#module_utilities)
**Returns**: <code>object</code> - Data and http status code as object `{ data, status }`

* * *

<a name="module_utilities.patch"></a>

### utilities.patch() ⇒ <code>object</code>
Convenience function invokes `utilities.fetch({..., method: "PATCH"})`.

**Kind**: static method of [<code>utilities</code>](#module_utilities)
**Returns**: <code>object</code> - Data and http status code as object `{ data, status }`

* * *

<a name="module_utilities.destroy"></a>

### utilities.destroy() ⇒ <code>object</code>
Convenience function invokes `utilities.fetch({..., method: "DELETE"})`.

**Kind**: static method of [<code>utilities</code>](#module_utilities)
**Returns**: <code>object</code> - Data and http status code as object `{ data, status }`

* * *

<a name="module_utilities.fetch"></a>

### utilities.fetch() ⇒ <code>object</code>
Ajax request utility using the browser's built in fetch API.

**Kind**: static method of [<code>utilities</code>](#module_utilities)
**Returns**: <code>object</code> - Data and http status code as object `{ data, status }`

* * *

<a name="module_views"></a>

## views

* [views](#module_views)
    * [.SignInView()](#module_views.SignInView)
    * [.SignUpView()](#module_views.SignUpView)
    * [.StartView()](#module_views.StartView)


* * *

<a name="module_views.SignInView"></a>

### views.SignInView()
Component renders a sign in view.

**Kind**: static method of [<code>views</code>](#module_views)

* * *

<a name="module_views.SignUpView"></a>

### views.SignUpView()
Component renders a registration view.

**Kind**: static method of [<code>views</code>](#module_views)

* * *

<a name="module_views.StartView"></a>

### views.StartView()
Component renders the start view.

**Kind**: static method of [<code>views</code>](#module_views)

* * *

