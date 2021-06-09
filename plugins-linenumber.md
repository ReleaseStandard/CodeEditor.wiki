# LineNumber
LineNumber widget manage displaying line number.<br />

# Java plugin
For example to disable the line number panel from a plugin:<br />
```java
public class DisableLineNumberPanelOnScaleEnd extends Plugin {

    public DisableLineNumberPanelOnScaleEnd(CodeEditor editor) {
        super(editor);
        subscribe(UserInputEvent.TYPE_USERINPUT);
    }


    @Override
    protected void handleEventDispatch(Event e, String type, String subtype) {
        if ( subtype == UserInputEvent.ONSCALEEND ) {
            WidgetManagerEvent wme = new WidgetManagerEvent(WidgetManagerEvent.TOGGLE);
            wme.putArg("linenumberpanel");
            emit(wme);
        }
    }


}
```