In controller.js the Controller object takes the passed in view and model and acts as a controller between them.

[[https://github.com/Sumerian812/ToDoApp/blob/wip/DocImages/app28.png]]
 
Its view property gets bound to certain events such as `'newTodo'`, `'itemEdit'` and so forth. These events call anonymous functions, most of which get passed in the todo item. When the anonymous function is called, the corresponding named function runs. 

Example: A new todo is created. This is called the `'newTodo'` event. When the event is triggered with the event name and the anonymous function – which gets the new todo's title passed in –, the method `.addItem` gets the same title passed in. 

[[https://github.com/Sumerian812/ToDoApp/blob/wip/DocImages/app24.png]]

### `.showAll`

Reads the data from the model and triggers the view to render all data. 

### `.showActive`

Reads only the active items from the model and triggers the view to render these items.

### `.showCompleted`

Reads only the completed items and triggers the view to render these items. 

### `.addItem`

Within the `.addItem` method from the Controller object, if the removing of whitespace from the new item returns an empty string, the function is exited. Otherwise, the controller's model property's method `.create` runs. This method renders the view to clear the input field and runs the `._filter` method, which forces a repainting of the todo items. 

[[https://github.com/Sumerian812/ToDoApp/blob/wip/DocImages/app23.png]]

### `.editItem`

Receives the id of the item to be edited and forces the model to read this item. This triggers the view to render with the event name `'editItem'`, the item's id and title.

### `.editItemSave`

Receives the id of the item that is being edited and the edited item title. If the new title contains whitespace before or after, it is removed. If the title is not empty, the storage is updated. `Model.update` calls the rendering of the view with the event name `'editItemDone'`. If the title is empty, the item gets deleted via its id. 

### `.editItemCancel`

Cancels the editing mode of an item by finding it via its id and then rendering the the view with the `.editItemDone` method.

[[https://github.com/Sumerian812/ToDoApp/blob/wip/DocImages/app22.png]]

### `.removeItem`

Receives the id of the item to remove from the DOM and storage. This triggers the model to be read and to remove the item with the matching ID. The view gets rendered with the event `'removeItem'` and the item's id. Finally, the `._filter` method forces a repainting of the todo items. 

### `.removeCompletedItems`

Reads all completed items from storage, removes each item from the DOM and storage via its id. 

[[https://github.com/Sumerian812/ToDoApp/blob/wip/DocImages/app21.png]]

### `.toggleComplete`

Toggles an item's complete state by triggering model.update which sets the item's completed status in storage. `View.render` is then triggered to show the completed item. If the `silent` parameter equals to false, the view is re-filtered. 

### `.toggleAll`

Toggles all items to complete or active. Reads all items and sets each of them to completed/active. 
If true is passed in, it reads all items that are not true and sets them to true/completed. If false is passed in, it reads all items that are not false and sets them to false/active.
The silent parameter is set to true, so the view does not get re-filter for each item, but once at the end of the 'for each loop' for all.

### `._updateCount`

Updates the number of total, active and completed todos. Starts by counting all items, then renders the view to show all active items. Next, it renders the view to display the `'clearCompletedButton'` in case the number of completed todos is larger than zero. 
If the numbers of items equals the number of completed todos, the view is triggered with the `'toggleAll'` event. The `'contentBlockVisibility'` event is triggered, when at least one todo exists. 

[[https://github.com/Sumerian812/ToDoApp/blob/wip/DocImages/app20.png]]

### `._filter`

Sets the active route variable by capitalizing the first letter, followed by the remaining letters.
Updates the count to define how many items are completed/active. Checks whether a re-filtering is forced, if the last active route isn't `'all'` or if routes are being changed. In this case, `this.show` is concatenated with the active route. Finally, the current active route becomes the last active route. 

### `._updateFilterState`

Stores a reference to the current page.  If there is no hash, the active route becomes `'All'`. Next, the `._filter` method forces the re-filtering of the items and the view is rendered to the current page.
