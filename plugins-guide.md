# Setup the system
## Android studio
Create a new application in android studio : example empty activity.<br />
Then add this to the toplevel ```build.gradle```:<br/>
```Gradle
allprojects {
  repositories {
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
Avaliable system plugins to interact with and various example are provided on the [system plugins](SystemPlugins) section of the wiki.<br />
# My first plugin : red keywords
Enough talks, here is an example of a [ColorPlugin](plugins-color).<br />
It will change the current theme and put keywords of languages to red.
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
You can distribute plugin your plugin via jitpackio (beginner), github Packages, mavenCentral (hard).<br />
### Distribution via jitpack.io
top level ```build.gradle```
```Gradle
allprojects {
  repositories {
    maven { url 'https://jitpack.io' }
  }
}
```
module level ```build.gradle```
```Gradle
dependencies {
  implementation 'com.github.myname:repoNameOfThePlugin:tag'
}
```
### Distribution via mavenCentral
top level ```build.gradle```
```Gradle
allprojects {
  repositories {
    mavenCentral()
  }
}
```
module level ```build.gradle```
```Gradle
dependencies {
  implementation 'io.github.myname:repoNameOfThePlugin:tag'
}
```
# Plugin usage
```java
CodeEditor editor;
editor.plugins.put(new MyAwesomePlugin());
```



