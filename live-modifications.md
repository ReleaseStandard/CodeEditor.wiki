# Live modifications
This guide show you how to get a system that apply directly coded modifications on the plugin you develop.<br />
### Create your workspace
Let's we want to modify application and java language analyzer.<br />
```bash
mkdir CodeEditor
cd CodeEditor
git clone --depth=1 https://github.com/ReleaseStandard/CodeEditor-application
git clone --depth=1 https://github.com/ReleaseStandard/CodeEditor-language-java
./workon CodeEditor-language-java
```
Then you can make your modifications to CodeEditor-language-java.<br />
When you have finished, use:<br />
```bash
cd CodeEditor
./stopwork CodeEditor-language-java
```
### On you own plugin
```bash
cd CodeEditor/..
git clone --depth=1 https://github.com/smartGuy/CodeEditor-smartplugin
cd CodeEditor
./workon CodeEditor-smartplugin
```
Then you can work on modification from the CodeEditor-smartplugin directory.<br />