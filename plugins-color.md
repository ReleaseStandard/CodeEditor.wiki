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
    public void apply() {
        HashMap<Integer, Integer> colors = new HashMap<Integer, Integer>() {{
            put(KEYWORD, 0xFFFF0000);
        }};
        emit(new ColorSchemeEvent(ColorSchemeEvent.UPDATE_THEME,colors));
    }
}
```
The emit() call will the HashMap that you created on the color widget.<br />
Then you have to setup CodeEditor theme like so:<br />
```java
RedKeywords theme = new RedKeywords(codeEditor);
theme.apply();
```
Colors keywords of your editor will be red.<br />




