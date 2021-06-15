# Live modifications
This guide show you how to get a system that apply directly coded modifications on the plugin you develop.<br />
```bash
git clone --depth=1 https://github.com/ReleaseStandard/CodeEditor-application
```
Then you must include the plugin you want to work on (eg work on java language plugin):
```bash
cd CodeEditor-application
git submodule add https://github.com/ReleaseStandard/CodeEditor-language-java
```
Register your plugin into codeeditor:<br />
```java
CodeEditor editor = findViewById();
editor.plugins.put(new MyPlugin())
```
Then launch build to verify that all is good:<br />
```bash
./gradlew assemble
```

To commit plugin modifications: <br />
```bash
cd CodeEditor-application
git add .
git commit -m "Smart stuff"
git push origin
```