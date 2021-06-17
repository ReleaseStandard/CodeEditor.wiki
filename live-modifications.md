# Live modifications
This guide show you how to get a system that apply directly coded modifications on the plugin you develop.<br />
### First clone CodeEditor repository
```bash
git clone https://github.com/ReleaseStandard/CodeEditor
cd CodeEditor
git submodule update --init --recursive
```
This will clone all official plugins.<br />
Let's say you want to work on official module language-java, then you have to do:<br />
```bash
cd CodeEditor-application
./workon CodeEditor-language-java
```
This will link CodeEditor/CodeEditor-language-java.<br />
Then working on language-java.<br />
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