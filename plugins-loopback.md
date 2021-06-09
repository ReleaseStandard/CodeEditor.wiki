# Loopback
Loopback plugin is very simple, it is used for inter plugins communication.<br />
Let's say to plugin PluginA, PluginB wants to communicate : <br />
# Java plugin
```java
class PluginB extends Plugin {

    public PluginB(CodeEditor editor) {
         super(editor);
         subscribe(LoopbackEvent.TYPE_LOOPBACK);
    }
    @Override
    protected void handleEventDispatch(Event e, String type, String subtype) {
        if ( subtype.equald(LoopbackEvent.PLUGINS_BROADCAST) ) {
            String arg = (String) e.getArg(0);
            if ( arg.equals("loopbackFromPluginA") ) {
                Logger.debug("Msg received from pluginA");
            }
        }
    }
    
}

class PluginA extends Plugin {

    public PluginA(CodeEditor editor) { 
           super(editor);
           subscribe(UserInputEvent.TYPE_USERINPUT);
    }

    @Override
    protected void handleEventDispatch(Event e, String type, String subtype) {
        if ( subtype.equals(UserInputEvent.ONDOUBLETAP) ) {
            LoopbackEvent le = new LoopbackEvent(LoopbackEvent.PLUGINS_BROADCAST));
            le.putArg("loopbackFromPluginA");
            emit(le);
        }
    }
}
```
So after you've added theses two plugins to the plugin container, each time user double tap on the screen, Msg received from pluginA is displayed.