Transforms plain JavaScript functions into shorter function similar to the selectors provided in jQuery. 

[[https://github.com/Sumerian812/ToDoApp/blob/wip/DocImages/app2.png]]

### `.qs`

Query selector that receives the `selector` and `scope`.

### `.qsa`

Query all selector that receives a `selector` and `scope`. 

### `&on`
Event listener wrapper that receives a `target`, `type`, `callback` and a boolean value.

### `$delegate`

Attaches a `handler` to an event for all elements that match the selector. `hasMatch` calls the `potentialElements` and `targetElement` and returns the index of the matching element. If this index is larger or equal to zero, `hasMatch` is set to `true` and the `handler` function calls the `targetElement` and the event. In case of a `'blur'` or `'focus'` event, `useCapture` is set to `true`. This variable along with the `target`, `type` and the `callback` is passed into the `$on` method.

[[https://github.com/Sumerian812/ToDoApp/blob/wip/DocImages/app1.png]]

### `$parent`

Receives an `element` and finds its parent element with the given  `tagName`. Returns if no parent exists. Otherwise, if the `element`'s parent tag name and the received `tagName` match, the `parentNode` of the received `element` is returned. If a parent node exists, but its tag name does not match the passed in tag name, the `element.parentNode` and passed in `tagName` are returned. 