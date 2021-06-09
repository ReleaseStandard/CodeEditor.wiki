# UserInput
Plugins can subscribe to user input.<br />
For instance below defined plugin will change editor background to green when user begin scaling.<br />

# Java plugin
```java
public class ChangeBackgroundOnScroll extends Plugin {

    public ChangeBackgroundOnScroll(CodeEditor editor) {
        super(editor);
        subscribe(UserInputEvent.TYPE_USERINPUT);
    }


    @Override
    protected void handleEventDispatch(Event e, String type, String subtype) {
        if ( subtype.equals(UserInputEvent.ONSCALEBEGIN) ) {
                ColorSchemeEvent cse = new ColorSchemeEvent(ColorSchemeEvent.UPDATE_COLOR, R.styleable.CodeEditor_widget_color_wholeBackground,0xFF00FF00);
                emit(cse);
        }
    }


}
```