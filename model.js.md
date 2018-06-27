Creates a new model instance and connects it to the user's local storage. 

[[https://github.com/Sumerian812/ToDoApp/blob/wip/DocImages/app17.png]]

### `.create`

Receives a title and a callback function and creates a new model. The title is the passed in title, otherwise it is an empty string. The callback is either the passed in function, otherwise it is an empty function.

A `.newItem` object is created. The `title` property is the passed in title without the whitespace. Its completed state is by default set to `false`. 

The new item along with the `callback` function is then passed on to the `.save` method of the storage (see [store.js](https://github.com/Sumerian812/ToDoApp/wiki/store.js) `.save`).

[[https://github.com/Sumerian812/ToDoApp/blob/wip/DocImages/app12.png]]

### `.read`

Finds and returns a matching model in the local storage. It receives a `query` to match against and a `callback` function to run when a match has been found. The `query` can be a string, object or number. The callback function is the passed in `callback` or an empty function. 

If the query type is a function, this function is set as the `callback`. Returned are all elements for which the callback function returns `true`.

If the query type is a string or number, it is parsed as an integer to base ten. The `.find` method from storage finds any items in the storage that match the given id/parsed integer and runs the `callback` function (see [store.js](https://github.com/Sumerian812/ToDoApp/wiki/store.js) `.find`). 

The query type can also be an object to match the storage against and run the given `callback`.

[[https://github.com/Sumerian812/ToDoApp/blob/wip/DocImages/app11.png]]

### `.update`

Updates a `Model` by giving it an `id`, the `data` to update, and a `callback` function to fire when the update is completed. Passes these arguments to the `storage.save` method (see [store.js](https://github.com/Sumerian812/ToDoApp/wiki/store.js) `.save`).

### `.remove`

Receives an `id` and a `callback` and removes a `Model` from the local storage (see [store.js](https://github.com/Sumerian812/ToDoApp/wiki/store.js) `.remove`).

### `.removeAll`

Receives a `callback` to run after the storage is cleared. Fires the `storage.drop` method (see [store.js](https://github.com/Sumerian812/ToDoApp/wiki/store.js) `.drop`).

### `.getCount`

Receives a `callback` function. Declares a new object with the properties for `active`, `completed` and `total` todos. Fires the `storage.findAll` method and counts the active/completed/total todos (see [store.js](https://github.com/Sumerian812/ToDoApp/wiki/store.js) `.findAll`). Passes the `todos` object into the `callback` function. 

