# Live modifications
This guide show you how to get a system that apply directly coded modifications on the plugin you develop.<br />
### First clone [CodeEditor](https://github.com/ReleaseStandard/CodeEditor) repository
```bash
git clone https://github.com/ReleaseStandard/CodeEditor
cd CodeEditor
git submodule update --init --recursive
```
This will clone all official plugins.<br />
Let's say you want to work on official module [language-java](https://github.com/ReleaseStandard/CodeEditor-language-java), then you have to do:<br />
```bash
cd CodeEditor-application
./workon CodeEditor-language-java
```
This will link folder CodeEditor/CodeEditor-language-java.<br />
Then you can work on [language-java](https://github.com/ReleaseStandard/CodeEditor-language-java).<br />
When you have finished, to unlink, use:<br />
```bash
cd CodeEditor-application
./stopwork CodeEditor-language-java
```
### On you own plugin
```bash
cd CodeEditor/
git clone --depth=1 https://github.com/smartGuy/CodeEditor-smartplugin
cd CodeEditor-application
./workon CodeEditor-smartplugin
```
### Issues
**When working on [application](https://github.com/ReleaseStandard/CodeEditor-application), modifications from the [editor](https://github.com/ReleaseStandard/CodeEditor-editor) are not shown.**<br />
You have to sync IDE with files, you can use one of the following:<br />
 - File > Sync Project with Gradle Files
 - Alt+f Alt+g

**Compilation of the [application](https://github.com/ReleaseStandard/CodeEditor-application) is working but [application](https://github.com/ReleaseStandard/CodeEditor-application) crash at runtime with a class/method not found**<br />
This issue occur probably on a dependency of [editor](https://github.com/ReleaseStandard/CodeEditor-editor). You have to include theses missing dependencies in [application](https://github.com/ReleaseStandard/CodeEditor-application).<br />
ex: jackson library. More details [here](https://developer.android.com/studio/projects/android-library#Considerations).<br />
<br />
**Gradle cache**<br />
If you cannot get the latest version of a module, eg the latest changes, then you probably have to refresh dependencies with the following:<br />
```bash
./gradlew --refresh-dependencies assemble
```