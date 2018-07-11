Creates a new client side `Store` object and will create an empty collection if no collection already exists. The local storage object is then turned into a string. The passed in callback calls with the argument `this` the name of the local storage object.

[[https://github.com/Sumerian812/ToDoApp/blob/wip/DocImages/app10.png]]

[[https://github.com/Sumerian812/ToDoApp/blob/wip/DocImages/app9.png]]

### `.find`

Finds an item in storage that matches the given query and calls the `callback`. If no callback is passed in, the method returns. Otherwise, the `todos` array is parsed into an object and stored in the `todo` variable. The callback is called with the `this` argument and the `.filter` method, which creates a new array containing the elements that match the function. If all properties in the query object equal a `todo` property, the method returns `true`, otherwise `false`. 

[[https://github.com/Sumerian812/ToDoApp/blob/wip/DocImages/app8.png]]

### `.findAll`

Receives a `callback` to be fired after retrieving all `data` from a collection.

[[https://github.com/Sumerian812/ToDoApp/blob/wip/DocImages/app7.png]]

### `.save`

Saves the given data to the database. Receives the `data`, a `callback` and `id`. Stores the parsed local storage in the `data` variable. Accesses the datas todos and stores them in the `todo` variable. Assigns a `callback`, which can be an empty function.

If an `id` was provided, it finds the object within the `todos` array. For each key in the updated data, the object in the `todos` array is changed. 

The database is set to the stringified data and the `callback` calls with the argument ´this´ and the `todos` array. 

If no `id` is provided, a new `id` is generated. A random number is divided by the current timestamp to ensure a unique number. The result is converted to a string, which contains the first six numbers after the decimal. The new `id` is then parsed as an integer and set as the new data's id. This object is then pushed into the todos array. The database is set to the stringified data, and the `callback` function calls with the argument `this` and the updated data. 

[[https://github.com/Sumerian812/ToDoApp/blob/wip/DocImages/app6.png]]

### `.remove`

Receives an `id` and a `callback`; removes an item based on the given `id`. Gets a reference to the `todos` array, and finds the item with the matching `id`. The item is then removed from the `todos` array.  The database is set to the stringified data and the `callback` calls with the argument ´this´ and the `todos` array. 

### `.drop`

Drops the entire storage. Empties the `todos` array and starts with a new, empty storage. 
