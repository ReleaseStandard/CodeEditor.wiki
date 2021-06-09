# WidgetManager
WidgetManager is used to disable any widget : disable event reception + remove it from gui.<br />

# Java plugin
For example to disable the line number panel from a plugin:<br />
```java
WidgetManagerEvent wme = new WidgetManagerEvent(WidgetManagerEvent.TOGGLE);
wme.putArg("linenumberpanel");
emit(wme);
```