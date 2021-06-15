This page aim to explain what have been done in CodeEditor, how it is maid. If you're searching on how to extends CodeEditor, you should rater check the Plugin section.


# Patterns
### MVC
Basic MVC pattern have been applied to CodeEditor.<br />
User interact with the View (eg scroll, tap, doubletap), eg input text into CodeEditor.<br />
Theses events cause update in the model that contains the data, private text field code.<br/>
This organization separate methods that are used to display stuff to users from methods that are used to compute the data.<br />
So you will find a package mvc in CodeEditor.<br />
eg all widgets are mvc structured.<br />
# Plugin system
CodeEditor wants to be open to extension, so we will have multiple plugins that access CodeEditor functionnalities at the same time, we need to control that stuff.<br />
We got hard-to-do plugins called widgets, plugins writted by users can interact and use them via events system below.<br />
### Programmer point of view
Events emit() dispatch() system is used by the plugin system and control widgets access by plugins. [#30](https://github.com/Rosemoe/CodeEditor/issues/30)<br />
With the RedColors example plugin, we have the following system:<br />
<img src="https://github.com/ReleaseStandard/CodeEditor/wiki/redcolors.png" /><br />
**1** User can the method apply of his color plugin, ColorSchemeEvent is emitted.<br />
**2** Event is enqueued in a priority queue, events are procedeed by priority.<br />
**3** Event is emitted on all widgets, here also by widget priority (some widget may have higher priority that orthers).<br />
**4** Each widget decide on his dispatch() method if he will accept the event based on his subscription parameters.<br />
**5** The event queue of the colorWidget is processing events, handleDispatch() provide th implementation on how a plugin change the color scheme.
### Version control
Plugin have a separate version control space : git submodule. Each plugin have it's own. So you can host plugin in a separate repo from CodeEditor ones. <br />
ex, app level build.gradle:<br />
```bash
dependencies {
  implementation 'com.github.ReleaseStandard.CodeEditor:CodeEditor-editor:latest'
  implementation 'com.github.smartGuy:smartStuff:latest'
}
```
ex, app level build.gradle:<br />
```bash
dependencies {
  implementation 'com.github.ReleaseStandard.CodeEditor:CodeEditor-editor:latest'
  implementation 'com.github.ReleaseStandard.CodeEditor:CodeEditor-language-java:latest'
}
```