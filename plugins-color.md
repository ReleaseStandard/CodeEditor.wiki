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
                    put(BASE03, 0xFF002b36);
                    put(BASE02, 0xFF073642);
                    put(BASE01, 0xFF586e75);
                    put(BASE00, 0xFF657b83);
                    put(BASE0, 0xFF839496);
                    put(BASE1, 0xFF93a1a1);
                    put(BASE2, 0xFFeee8d5);
                    put(BASE3, 0xFFfdf6e3);
                    put(ACCENT1, 0xFFb58900); // KEYWORD
                    put(ACCENT2, 0xFFcb4b16); // SECONDARY_KEYWORD
                    put(ACCENT3, 0xFFdc322f); // UNDERLINE
                    put(ACCENT4, 0xFFd33682); // ID_VARIABLE
                    put(ACCENT5, 0xFF6c71c4); // ID_CLASS
                    put(ACCENT6, 0xFF268bd2); // ID_FUNCT
                    put(ACCENT7, 0xFF2aa198); // LITERAL
                    put(ACCENT8, 0xFF859900); // PUNCT
                }};
            }
        }.apply();
```

