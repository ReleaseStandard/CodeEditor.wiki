# UserInput
Plugins can subscribe to user input.<br />
For instance below defined plugin will change editor background to green when user begin scaling.<br />

# Java plugin
```java
public class ChangeBackgroundOnScroll extends Plugin {

    CodeEditor editor;
    @Override
    protected void handleEventEmit(Event e) {
        editor.widgets.dispatch(e);
    }

    public ChangeBackgroundOnScroll(CodeEditor editor) {
        super();
        this.editor = editor;
        subscribe(UserInputEvent.TYPE_USERINPUT);
    }


    @Override
    protected void handleEventDispatch(Event e, String type, String subtype) {
        Logger.debug("Event e, type=",type," has been received");
        if ( e.getSubType() == UserInputEvent.ONSCALEBEGIN ) {
                Logger.debug("Multiple tap detected, sending background color change");
                ColorSchemeEvent cse = new ColorSchemeEvent(ColorSchemeEvent.UPDATE_COLOR, R.styleable.CodeEditor_widget_color_wholeBackground,0xFF00FF00);
                editor.widgets.dispatch(cse);
        }
    }


}
```