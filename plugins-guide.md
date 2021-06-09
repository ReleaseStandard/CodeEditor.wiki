# Tools
TODO tools section
# Plugin system
In code editor some "system plugins" called widgets have been built. Writing system plugins can be difficult.<br />
Users will find more interesting to write normal plugins.<br />
Normal plugins can interact with widgets based on an event system.<br />
Avaliable widgets to interact with and various example are provided on the "widget" section of the wiki.<br />
# My first plugin : red keywords
Enough talks, here is an example of a ColorPlugin taken from Widgets/Colors section.
```bash
new ColorPlugin(editor) {
    public HashMap<Integer, Integer> getColors() {
         return new HashMap<Integer, Integer>() {{
             put(KEYWORD, 0xffff0000);
         }};
    }
}.apply();
```