<a name="module_store/models/entity"></a>

## store/models/entity
Entity is a solution for writing too much boilerplate Redux
code.<br>

I identified a trend in state management while I was writing the
components for the Surprise Me app: Redux thunk follows the same old
tried-and-true REST conventions. That is, Redux and Thunk manage
collections and entities using standard CRUD operations found in
REST.<br>

There are big aspirations for this project, and big time-savings
implications with the new workflow that this library introduces. For
instance, let's analyze a typical, non-Entity Redux workflow:<br>

1. Create the reducer and add the reducer to the root reducer,
1. Write an action and a thunk to transact with an API endpoint,
1. Write a request body from thunk arguments to send to the API as an
   async fetch request,
1. Retrieve and parse the data,
1. Dispatch the data to the reducer as a payload,
1. Reducer handles all state changes, potentially several more lines of
   code,
1. Finally...the reducer returns the new copy of state.<br>

While Redux gives the developer the flexibility for configuration, this
(in my mind) is far too much configuration for state changes that
predictably follow patterns.<br>

Consider the new workflow introduced with Entity:<br>

1. Write a model that extends EntityCollectionBase (or variant of),
1. Write a model that extends EntityBase (or variant of),
1. Create the reducer and add the reducer to the root reducer,
1. Write an action and a thunk to transact with an API endpoint,
1. Use one of post, put, patch, get or delete instance methods from the
   collection to transfer state to the API,
1. Dispatch the data to reducer as a payload,
1. Reducer simply returns a copy of the collection (no state management
   is needed in the reducer, it has already been handled in the
   thunk).<br>

You may notice that there isn't even a need for a reducer in this
workflow. Precisely! Future developments of Entity will do away with the
need to write the reducers *and* the actions *and* the thunks. At its
core, Entity will use Redux and Redux Thunk for powerful state
management tools. Entity will do away with the need to configure the
parts of Redux and Redux Thunk that ultimately follow patterns, so the
developer can focus their attention on the interface.

Now finally, let's analyze what this will look like in a future version
of Entity:

1. Define your manager, collection and entity models in the
   entity.config.js file,
1. Dispatch changes from frontend code using REST standards of post,
   put, patch, get and delete,
1. Either receive a modified state object or a cached error message as a
   result.<br>

So much simpler, eh? I'm excited to continue to develop this library so
I (and hopefully even you!) can stop writing excessive code. Until
then...cheers!

**Author**: Ben Bolthouse  

* [store/models/entity](#module_store/models/entity)
    * *[.EntityCollectionBase](#module_store/models/entity.EntityCollectionBase)*
        * *[new exports.EntityCollectionBase(Entity, endpoint)](#new_module_store/models/entity.EntityCollectionBase_new)*
        * *[.produceFrom(data)](#module_store/models/entity.EntityCollectionBase+produceFrom) ⇒ <code>this</code>*
        * *[.filter(...predicates)](#module_store/models/entity.EntityCollectionBase+filter) ⇒ <code>object</code> \| <code>EntityBase</code> \| <code>null</code>*
        * *[.add(entity)](#module_store/models/entity.EntityCollectionBase+add) ⇒ <code>true</code>*
        * *[.remove(entity)](#module_store/models/entity.EntityCollectionBase+remove) ⇒ <code>true</code>*
        * *[.copy()](#module_store/models/entity.EntityCollectionBase+copy) ⇒ <code>object</code>*
    * *[.EntityLocalStorageBase](#module_store/models/entity.EntityLocalStorageBase)*
        * *[new exports.EntityLocalStorageBase(Entity, endpoint, localStorageKey)](#new_module_store/models/entity.EntityLocalStorageBase_new)*
        * *[.syncToLocalStorage()](#module_store/models/entity.EntityLocalStorageBase+syncToLocalStorage) ⇒ <code>true</code>*
        * *[.syncFromLocalStorage()](#module_store/models/entity.EntityLocalStorageBase+syncFromLocalStorage) ⇒ <code>true</code>*
    * *[.EntityBase](#module_store/models/entity.EntityBase)*
        * *[new exports.EntityBase(endpoint)](#new_module_store/models/entity.EntityBase_new)*
        * *[.produceEntityFrom(data)](#module_store/models/entity.EntityBase+produceEntityFrom) ⇒ <code>this</code>*
        * *[.copy()](#module_store/models/entity.EntityBase+copy) ⇒ <code>object</code>*
    * *[.EntityDismissibleBase](#module_store/models/entity.EntityDismissibleBase)*
        * *[.dismiss()](#module_store/models/entity.EntityDismissibleBase+dismiss) ⇒ <code>this</code>*
        * *[.see()](#module_store/models/entity.EntityDismissibleBase+see) ⇒ <code>this</code>*
        * *[.produceDismissibleFrom(config)](#module_store/models/entity.EntityDismissibleBase+produceDismissibleFrom) ⇒ <code>null</code>*

<a name="module_store/models/entity.EntityCollectionBase"></a>

### *store/models/entity.EntityCollectionBase*
Abstract class representing a collection of entities.

**Kind**: static abstract class of [<code>store/models/entity</code>](#module_store/models/entity)  

* *[.EntityCollectionBase](#module_store/models/entity.EntityCollectionBase)*
    * *[new exports.EntityCollectionBase(Entity, endpoint)](#new_module_store/models/entity.EntityCollectionBase_new)*
    * *[.produceFrom(data)](#module_store/models/entity.EntityCollectionBase+produceFrom) ⇒ <code>this</code>*
    * *[.filter(...predicates)](#module_store/models/entity.EntityCollectionBase+filter) ⇒ <code>object</code> \| <code>EntityBase</code> \| <code>null</code>*
    * *[.add(entity)](#module_store/models/entity.EntityCollectionBase+add) ⇒ <code>true</code>*
    * *[.remove(entity)](#module_store/models/entity.EntityCollectionBase+remove) ⇒ <code>true</code>*
    * *[.copy()](#module_store/models/entity.EntityCollectionBase+copy) ⇒ <code>object</code>*

<a name="new_module_store/models/entity.EntityCollectionBase_new"></a>

#### *new exports.EntityCollectionBase(Entity, endpoint)*

| Param | Type | Description |
| --- | --- | --- |
| Entity | <code>EntityBase</code> | Entity managed by this collection |
| endpoint | <code>String</code> | API endpoint to which requests are sent |

<a name="module_store/models/entity.EntityCollectionBase+produceFrom"></a>

#### *entityCollectionBase.produceFrom(data) ⇒ <code>this</code>*
Creates the initial collection of entities from an array of mappable
data objects.

**Kind**: instance method of [<code>EntityCollectionBase</code>](#module_store/models/entity.EntityCollectionBase)  

| Param | Type |
| --- | --- |
| data | <code>Array.&lt;Object&gt;</code> | 

<a name="module_store/models/entity.EntityCollectionBase+filter"></a>

#### *entityCollectionBase.filter(...predicates) ⇒ <code>object</code> \| <code>EntityBase</code> \| <code>null</code>*
Returns entities filtered by predicates.

**Kind**: instance method of [<code>EntityCollectionBase</code>](#module_store/models/entity.EntityCollectionBase)  
**Returns**: <code>object</code> \| <code>EntityBase</code> \| <code>null</code> - If a single entity is filtered
from the collection then that entity will be returned. If multiple
entities are filtered then those entities will be returned in an
object with each entity's id attribute being the key and the entity
being the value. If no entities are filtered then null will be
returned.  

| Param | Type |
| --- | --- |
| ...predicates | <code>function</code> | 

<a name="module_store/models/entity.EntityCollectionBase+add"></a>

#### *entityCollectionBase.add(entity) ⇒ <code>true</code>*
Adds an entity to the collection.

**Kind**: instance method of [<code>EntityCollectionBase</code>](#module_store/models/entity.EntityCollectionBase)  

| Param | Type |
| --- | --- |
| entity | <code>EntityBase</code> | 

<a name="module_store/models/entity.EntityCollectionBase+remove"></a>

#### *entityCollectionBase.remove(entity) ⇒ <code>true</code>*
Removes an entity from the collection.

**Kind**: instance method of [<code>EntityCollectionBase</code>](#module_store/models/entity.EntityCollectionBase)  

| Param | Type |
| --- | --- |
| entity | <code>EntityBase</code> | 

<a name="module_store/models/entity.EntityCollectionBase+copy"></a>

#### *entityCollectionBase.copy() ⇒ <code>object</code>*
Returns a Redux state copy.

**Kind**: instance method of [<code>EntityCollectionBase</code>](#module_store/models/entity.EntityCollectionBase)  
**Returns**: <code>object</code> - Copy of the collection.  
<a name="module_store/models/entity.EntityLocalStorageBase"></a>

### *store/models/entity.EntityLocalStorageBase*
Abstract class extends CollectionBase to provide additional
support for browser local storage state persistence.

**Kind**: static abstract class of [<code>store/models/entity</code>](#module_store/models/entity)  

* *[.EntityLocalStorageBase](#module_store/models/entity.EntityLocalStorageBase)*
    * *[new exports.EntityLocalStorageBase(Entity, endpoint, localStorageKey)](#new_module_store/models/entity.EntityLocalStorageBase_new)*
    * *[.syncToLocalStorage()](#module_store/models/entity.EntityLocalStorageBase+syncToLocalStorage) ⇒ <code>true</code>*
    * *[.syncFromLocalStorage()](#module_store/models/entity.EntityLocalStorageBase+syncFromLocalStorage) ⇒ <code>true</code>*

<a name="new_module_store/models/entity.EntityLocalStorageBase_new"></a>

#### *new exports.EntityLocalStorageBase(Entity, endpoint, localStorageKey)*

| Param | Type | Description |
| --- | --- | --- |
| Entity | <code>EntityBase</code> | Entity managed by this collection |
| endpoint | <code>String</code> | API endpoint to which requests are sent |
| localStorageKey | <code>String</code> | Name of local storage object |

<a name="module_store/models/entity.EntityLocalStorageBase+syncToLocalStorage"></a>

#### *entityLocalStorageBase.syncToLocalStorage() ⇒ <code>true</code>*
Synchronizes localStorage object from collection state.

**Kind**: instance method of [<code>EntityLocalStorageBase</code>](#module_store/models/entity.EntityLocalStorageBase)  
<a name="module_store/models/entity.EntityLocalStorageBase+syncFromLocalStorage"></a>

#### *entityLocalStorageBase.syncFromLocalStorage() ⇒ <code>true</code>*
Synchronizes collection state from localStorage object, selecting only
notifications that have not yet been dismissed.

**Kind**: instance method of [<code>EntityLocalStorageBase</code>](#module_store/models/entity.EntityLocalStorageBase)  
<a name="module_store/models/entity.EntityBase"></a>

### *store/models/entity.EntityBase*
Abstract class representing an entity.

**Kind**: static abstract class of [<code>store/models/entity</code>](#module_store/models/entity)  

* *[.EntityBase](#module_store/models/entity.EntityBase)*
    * *[new exports.EntityBase(endpoint)](#new_module_store/models/entity.EntityBase_new)*
    * *[.produceEntityFrom(data)](#module_store/models/entity.EntityBase+produceEntityFrom) ⇒ <code>this</code>*
    * *[.copy()](#module_store/models/entity.EntityBase+copy) ⇒ <code>object</code>*

<a name="new_module_store/models/entity.EntityBase_new"></a>

#### *new exports.EntityBase(endpoint)*

| Param | Type | Description |
| --- | --- | --- |
| endpoint | <code>String</code> | API endpoint to which requests are sent |

<a name="module_store/models/entity.EntityBase+produceEntityFrom"></a>

#### *entityBase.produceEntityFrom(data) ⇒ <code>this</code>*
Updates an entity from a data object with mappable key value pairs.

**Kind**: instance method of [<code>EntityBase</code>](#module_store/models/entity.EntityBase)  

| Param | Type |
| --- | --- |
| data | <code>object</code> | 

<a name="module_store/models/entity.EntityBase+copy"></a>

#### *entityBase.copy() ⇒ <code>object</code>*
Returns a Redux state copy.

**Kind**: instance method of [<code>EntityBase</code>](#module_store/models/entity.EntityBase)  
**Returns**: <code>object</code> - Copy of the entity.  
<a name="module_store/models/entity.EntityDismissibleBase"></a>

### *store/models/entity.EntityDismissibleBase*
Abstract class extends EntityBase to provide additional
functionality for marking entities as seen and/or dismissed by a user.

**Kind**: static abstract class of [<code>store/models/entity</code>](#module_store/models/entity)  

* *[.EntityDismissibleBase](#module_store/models/entity.EntityDismissibleBase)*
    * *[.dismiss()](#module_store/models/entity.EntityDismissibleBase+dismiss) ⇒ <code>this</code>*
    * *[.see()](#module_store/models/entity.EntityDismissibleBase+see) ⇒ <code>this</code>*
    * *[.produceDismissibleFrom(config)](#module_store/models/entity.EntityDismissibleBase+produceDismissibleFrom) ⇒ <code>null</code>*

<a name="module_store/models/entity.EntityDismissibleBase+dismiss"></a>

#### *entityDismissibleBase.dismiss() ⇒ <code>this</code>*
Marks an entity as dismissed by the user.

**Kind**: instance method of [<code>EntityDismissibleBase</code>](#module_store/models/entity.EntityDismissibleBase)  
<a name="module_store/models/entity.EntityDismissibleBase+see"></a>

#### *entityDismissibleBase.see() ⇒ <code>this</code>*
Marks an entity as seen by the user.

**Kind**: instance method of [<code>EntityDismissibleBase</code>](#module_store/models/entity.EntityDismissibleBase)  
<a name="module_store/models/entity.EntityDismissibleBase+produceDismissibleFrom"></a>

#### *entityDismissibleBase.produceDismissibleFrom(config) ⇒ <code>null</code>*
Updates a dismissible entity from a data object with mappable key value pairs.

**Kind**: instance method of [<code>EntityDismissibleBase</code>](#module_store/models/entity.EntityDismissibleBase)  
**Returns**: <code>null</code> - `null`  

| Param | Type |
| --- | --- |
| config | <code>Object</code> | 

