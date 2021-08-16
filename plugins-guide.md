# Setup the system
## Android studio
Create a new application in android studio : example empty activity.<br />
Then add this to the toplevel ```build.gradle```:<br/>
```Gradle
allprojects {
  repositories {
    ...
    maven { url 'https://jitpack.io' }
    mavenCentral()
  }
}
 ```
Then to your application level ```build.gradle```:<br/>
```Gradle
dependencies {
  implementation 'io.github.ReleaseStandard.CodeEditor:editor:+'
}
```
Click "Sync now".<br />
Now CodeEditor main classes should be imported into your application.<br />
Verify with simple command in java file:<br />
```java
CodeEditor codeEditor;
```

# Plugin system
In code editor some "system plugins" have been built. Writing system plugins can be difficult.<br />
Users will find more interesting to write normal plugins.<br />
Normal plugins can interact with system plugins based on an event system.<br />
Avaliable system plugins to interact with and various example are provided on the "system plugin" section of the wiki.<br />
# My first plugin : red keywords
Enough talks, here is an example of a ColorPlugin taken from Widgets/Colors section.<br />
It will change the current theme and put keywords to red.
```java
new ColorPlugin(editor) {
    public HashMap<Integer, Integer> getColors() {
         return new HashMap<Integer, Integer>() {{
             put(KEYWORD, 0xffff0000);
         }};
    }
}.apply();
```
# Plugin distribution
You can distribute plugin via github and jitpack io:<br />
Then your clients include use the plugin like this:<br />
Top level gradle:<br />
```Gradle
allprojects {
  repositories {
    ...
    maven { url 'https://jitpack.io' }
  }
}
```
app level gradle:<br />
```Gradle
dependencies {
  implementation 'com.github.myname:repoNameOfThePlugin:tag'
}
```
then in application main:<br />
```java
CodeEditor editor;
editor.plugins.put(new MyAwesomePlugin());
```
That's all.<br />
# Live modifications
With last teck, you have to push code of your plugin to github, wait jitpackio build to see modification in your application, let's say [CodeEditor-application](https://github.com/ReleaseStandard/CodeEditor-application).<br />
If you are interested into direct update plugins modifications, please check that [guide](live-modifications).



