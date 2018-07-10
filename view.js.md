Creates a `View` object, which receives the template argument. Within the `View` object, the key codes for adding and editing an item are defined. 

Furthermore, the `View` selects all necessary DOM elements for displaying the view such as the todo list, count, clear completed button, main and footer section, toggle all button and new todo input tag. 

[[https://github.com/Sumerian812/ToDoApp/blob/wip/DocImages/app19.png]]

### `._removeItem`

Receives the item's id and gets a reference to the item with the matching attribute. If the element exists, this child element is removed from the list. 

### `._clearCompletedButton`

Receives the number of completed items and a boolean value.

The number of completed todos is passed into the `clearCompletedButton` method from the template. If the count is larger than zero (see `clearCompletedButton` in [template.js](https://github.com/Sumerian812/ToDoApp/wiki/template.js)), `'Clear completed'` is returned. Otherwise an empty string is returned. The return is passed to the `$clearCompleted` property of the `View`, which sets its inner HTML so the button `Clear completed` or nothing is displayed. 

If the value for visible is `true`, i.e. the todo count is at least one, the content block is displayed. Otherwise, if no todos exist, the content block is not displayed. 

### `._setFilter`

Receives the current page. Finds the selected filter's class name in the DOM and sets it to an empty string, thereby making it no longer selected. Finds the filter that contains the current page and sets its class to selected. 

[[https://github.com/Sumerian812/ToDoApp/blob/wip/DocImages/app18.png]]

### `._elementComplete`

Receives an item's id and a boolean value. Finds the item with the matching id in the list and checks if it exists. If a match exists, and `completed` is `true`, its class is set to `'completed'`. Otherwise, if `completed` is `false`, it is set to an empty string.  
If `._elementComplete` was triggered through an event and not by clicking the checkbox next to it, for example the toggle all button was clicked while a new todo was in the input field, it is either checked or unchecked depending on its completed state (`true`/`false`).

### `._editItem`

Receives the id and current title of the todo to be edited. Gets a reference to that list item. If it exists in the DOM, its class name is set to the event `'editing'`. A new input element with the class name `'edit'` is created. The new input element is appended as a child element to the list item. Its field is set in focus and the items current title is set as its value.

[[https://github.com/Sumerian812/ToDoApp/blob/wip/DocImages/app16.png]]

### `._editItemDone`

When the editing of an item is complete, it is queried in the DOM via its id. If it exists, this list item's child node input with the class `edit` is selected and stored in the `input` variable. The input child is then removed from the list item. The class name `'editing'` from the list item is replaced with an empty string. 
With the `.querySelectorAll` method all labels from the list item are accessed. Each label's content is then set to the new title.

[[https://github.com/Sumerian812/ToDoApp/blob/wip/DocImages/app15.png]]

### `.render`

Renders the view given a view command and a parameter. Depending on the arguments, specific methods or properties from the view or template prototype are called. These methods or properties receive the given parameter.

Method example: `view.render('updateElementCount', activeTodos)` calls the `.itemCounter` method from the template (see [template.js](https://github.com/Sumerian812/ToDoApp/wiki/template.js) `.itemCounter`). Depending on the number of active todos, a string is returned. This string is then set as the `innerHTML` for the DOM element with the class `'todo-Count'`.

Property example: `view.render('contentBlockVisibility', {visible: todos.total > 0})` checks whether the `parameter.visible` is `true` or `false`. In case of `true`, `'block'` is passed to the `footer` and `main` property of the `View` prototype. Their `style` is set to display `block`; otherwise it is set to display `none`, i.e. the content block is not displayed when no todos exist. 

Via `viewCommands[viewCmd]();` the passed in `viewCmd` property from the `ViewCommands` object is accessed.  

[[https://github.com/Sumerian812/ToDoApp/blob/wip/DocImages/app14.png]]

### `._itemId`

Receives an element and finds it parent with the tag name `'li'`. Returns the element's id parsed as an integer to base ten.

### `._bindItemEditDone`

Attaches a handler to an event for all elements that match the given selector. The todo list itself is the target, `'li.edit'` the selector and `blur` the type; the last parameter is a handler function. 
If the edit event is not canceled via the escape key (see `._bindItemEditCancel`), the passed in event handler runs with the property's id and title. If the enter key was pressed, the keyboard focus from the element is removed. 

### `._bindItemEditCancel `

Receives a handler function and defines what happens when an item edit is canceled. If the key event is the escape key, the data attribute `'data-iscanceled'` is set to `true`. The focus from the element is removed and the handler runs with the item's id. 

[[https://github.com/Sumerian812/ToDoApp/blob/wip/DocImages/app13.png]]

### `.bind`

Receives an event – which was triggered by the user through interacting with the view – and binds it to the passed in handler function.

Example: 
`self.view.bind('newTodo', function (title) {self.addItem(title);});` binds the event `'newTodo'` to its unnamed handler function. 

An event listener (see `$on` in [helpers.js](https://github.com/Sumerian812/ToDoApp/wiki/helpers.js)) is attached to the `'new-todo'` DOM element and listens for a `'change'`. If the event is fired, the handler function runs with the elements value, i.e. the title. 

Within the handler function, this title is passed into the `.addItem` method form the `Controller`, where the `Model` creates the new todo and a re-filtering of the `View` is triggered (see [controller.js](https://github.com/Sumerian812/ToDoApp/wiki/controller.js) `.addItem`).
