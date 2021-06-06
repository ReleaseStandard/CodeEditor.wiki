# Loopback
Loopback plugin is very simple, it is used for inter plugins communication.<br />
Let's say to plugin PluginA, PluginB wants to communicate : <br />
# Java plugin
```java
class PluginB extends Plugin {

    CodeEditor editor;
    public PluginB(CodeEditor editor) { this.editor = editor; }
    @Override
    public boolean issubscribed(String type) {
        return ( type == LoopbackEvent.TYPE_LOOPBACK );
    }

    @Override protected void handleEventEmit(Event e) {
        editor.widgets.dispatch(e);
    }
    
    @Override
    protected void handleEventDispatch(Event e, String type, String subtype) {
        if ( subtype == LoopbackEvent.PLUGINS_BROADCAST ) {
            String arg = (String) e.getArg(0);
            if ( arg == "loopbackFromPluginA" ) {
                Logger.debug("Msg received from pluginA");
            }
        }
    }
    
}

class PluginA extends Plugin {

    CodeEditor editor;
    public PluginA(CodeEditor editor) { this.editor = editor; }
    @Override
    public boolean issubscribed(String type) {
        return ( type == UserInputEvent.TYPE_USERINPUT );
    }

    @Override protected void handleEventEmit(Event e) {
        editor.widgets.dispatch(e);
    }

    @Override
    protected void handleEventDispatch(Event e, String type, String subtype) {
        if ( subtype == UserInputEvent.ONDOUBLETAP ) {
            LoopbackEvent le = new LoopbackEvent(LoopbackEvent.PLUGINS_BROADCAST));
            le.putArg("loopbackFromPluginA");
            emit(le);
        }
    }
}
```
So after you've added theses two plugins to the plugin container, each time user double tap on the screen, Msg received from pluginA is displayed.