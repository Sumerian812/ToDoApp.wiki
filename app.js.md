The app.js file contains the global app. Within this file a new `Todo` object is created. This object receives the todo list's name as its parameter, which defines the name for the local storage. For the properties `model`, `template` and `view` the corresponding constructor functions are called. These will be explained later. The `controller` property of the `Todo` object calls the controller constructor function, which gets the `Todo` object's `model` and `view` passed in. 

[[https://github.com/Sumerian812/ToDoApp/blob/wip/DocImages/app30.png]]

In the next step, a new Todo object called `todo` is created. The function `setView` accesses the `controller` property of the new `todo` object and passes in the documents current location hash. This function can be found in the controller.js file at line 54. The passed in location hash can either be an empty string, `'active'` or `'completed'`. Depending on the argument, the view is rendered. 

[[https://github.com/Sumerian812/ToDoApp/blob/wip/DocImages/app29.png]]

The final lines of code in app.js set the view in the events of a page load or a hash change. 

