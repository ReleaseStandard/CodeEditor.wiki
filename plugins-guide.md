# Setup the system
## Android studio
Create a new application in android studio : example empty activity.<br />
Then add this to the toplevel build.gradle:<br/>
```Gradle
allprojects {
  repositories {
    ...
    maven { url 'https://jitpack.io' }
  }
}
 ```
Then to your application level build.gradle:<br/>
```Gradle
dependencies {
  implementation 'com.github.ReleaseStandard.CodeEditor:CodeEditor-editor:latest'
}
```
Click "Sync now".<br />
Now CodeEditor main classes should be imported into your application.<br />
Verify with simple command in java file:<br />
```java
CodeEditor codeEditor;
```

# Plugin system
In code editor some "system plugins" called widgets have been built. Writing system plugins can be difficult.<br />
Users will find more interesting to write normal plugins.<br />
Normal plugins can interact with widgets based on an event system.<br />
Avaliable widgets to interact with and various example are provided on the "widget" section of the wiki.<br />
# My first plugin : red keywords
Enough talks, here is an example of a ColorPlugin taken from Widgets/Colors section. It will change the current theme and put keywords to red.
```java
new ColorPlugin(editor) {
    public HashMap<Integer, Integer> getColors() {
         return new HashMap<Integer, Integer>() {{
             put(KEYWORD, 0xffff0000);
         }};
    }
}.apply();
```