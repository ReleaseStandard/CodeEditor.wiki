# Theme colors
CodeEditor use theming convention from [solarized theme](https://ethanschoonover.com/solarized/).<br />
<img src="https://raw.githubusercontent.com/altercation/solarized/master/img/solarized-palette.png" /><br />
A color is thus a basic scheme:<br />
 base*   : Background colors and normal text display.<br />
 accent* : Language analysis mostly.<br />

By convention:
  - keyword           : accent1 yellow<br />
  - secondary keyword : accent2 orange<br />
  - underline         : accent3 red<br />
  - id variable       : accent4<br />
  - id class          : accent5<br />
  - id function       : accent6<br />
  - literals          : accent7<br />
  - punctuation       : accent8<br />

As themer you can choose to provide all colors or none, it is up to you.<br />
If you don't specify a color, a default value will be applied (Check the none theme).<br />
WARNING: all colors are RGBA, so 0xFF0000 turn into 0x00FF0000 transparent color !<br />
# Java plugin
To create a theme you have to extend ColorPlugin class, Example below turn keywords into red.
```java
public class RedKeywords extends ColorPlugin {

    public RedKeywords(CodeEditor editor) {
        super(editor);
    }

    @Override
    public HashMap<Integer, Integer> getColors() {
        return new HashMap<Integer, Integer>() {{
            put(KEYWORD, 0xffff0000);
        }};
    }
}
```
The emit() call will the HashMap that you created on the color widget.<br />
Then you have to setup CodeEditor theme like so:<br />
```java
RedKeywords theme = new RedKeywords(codeEditor);
theme.apply();
```
Or in a one call concise way:
```java
new ColorPlugin(editor) {
    public HashMap<Integer, Integer> getColors() {
         return new HashMap<Integer, Integer>() {{
             put(KEYWORD, 0xffff0000);
         }};
    }
}.apply();
```
Colors keywords of your editor will be red.<br />
# Additionnal examples
Solarized theme, as defined upper
```java
        new ColorPlugin(editor) {
            public HashMap<Integer, Integer> getColors() {
                return new HashMap<Integer, Integer>() {{
                    put(R.styleable.CodeEditor_widget_color_base03, 0xFF002b36);
                    put(R.styleable.CodeEditor_widget_color_base02, 0xFF073642);
                    put(R.styleable.CodeEditor_widget_color_base01, 0xFF586e75);
                    put(R.styleable.CodeEditor_widget_color_base00, 0xFF657b83);
                    put(R.styleable.CodeEditor_widget_color_base0, 0xFF839496);
                    put(R.styleable.CodeEditor_widget_color_base1, 0xFF93a1a1);
                    put(R.styleable.CodeEditor_widget_color_base2, 0xFFeee8d5);
                    put(R.styleable.CodeEditor_widget_color_base3, 0xFFfdf6e3);
                    put(KEYWORD, 0xFFb58900);
                    put(SECONDARY_KEYWORD,0xFFcb4b16);
                    put(UNDERLINE,0xFFdc322f);
                    put(ID_VARIABLE, 0xFFd33682);
                    put(ID_CLASS, 0xFF6c71c4);
                    put(ID_FUNCT,0xFF268bd2);
                    put(LITERAL,0xFF2aa198);
                    put(PUNCT,0xFF859900);
                }};
            }
        }.apply();
```

