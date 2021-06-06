This page aim to explain what have been done in CodeEditor, how it is maid. If you're searching on how to extends CodeEditor, you should rater check the Plugin section.


# Patterns
### MVC
Basic MVC pattern have been applied to CodeEditor.<br />
User interact with the View (eg scroll, tap, doubletap), eg input text into CodeEditor.<br />
Theses events cause update in the model that contains the data, private text field code.<br/>
This organization separate methods that are used to display stuff to users from methods that are used to compute the data.<br />
So you will find a package mvc in CodeEditor.<br />
eg all widgets are mvc structured.<br />
### Event emit()/dispatch()
Events emit() dispatch() system is used by the plugin system and control widgets access by plugins. [#30](https://github.com/Rosemoe/CodeEditor/issues/30)
# Plugin system
CodeEditor wants to be open to extension, so we will have multiple plugins that access CodeEditor functionnalities at the same time, we need to control that stuff.

