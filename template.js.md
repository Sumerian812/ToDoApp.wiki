
The `htmlEscapes` object replaces offending characters, that could be wrongfully interpreted. The function `escapeHtmlChar` receives a `char` and returns its corresponding HTML escape.

The variable `reHasUnescapedHtml` returns a string containing the source text of the regular expression object.

In the `escape` function, the `.test` method executes a search for a match between the regular expression and the specified string. It returns `true `or `false`. If it returns `true`, the unescaped HTML is replaced.

[[https://github.com/Sumerian812/ToDoApp/blob/wip/DocImages/app5.png]]

### `Template`

Sets up the default template as an `<li>` string to be used in the view. 

[[https://github.com/Sumerian812/ToDoApp/blob/wip/DocImages/app4.png]]

### `.show`

Receives the `data` to be shown. Loops through the `data`, creates a `defaultTemplate` for each todo, sets `completed` and `checked` to empty strings. If the received todo is completed, the variables `completed` and `checked` are set accordingly. Replaces the templates placeholders with the todo's values. Sets the completed and checked placeholders. For each loop the template is concatenated to the view; when the loop has ended, the view is returned. 

[[https://github.com/Sumerian812/ToDoApp/blob/wip/DocImages/app3.png]]

### `.itemCounter`

Receives the number of `activeTodos`. If the number is larger than one, the `plural` variable is set to `'s'`; if it equals one, the variable is an empty string. Returns a string with the number of `activeTodos` and the `plural` variable. 

### `.clearCompletedButton`

Receives the number of `completedTodos`. If the number is larger than zero, `'Clear completed'` is returned, otherwise and empty string is returned. 