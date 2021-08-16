# Live modifications
### Quick guide
clone [CodeEditor](https://github.com/ReleaseStandard/CodeEditor) repository
```bash
git clone https://github.com/ReleaseStandard/CodeEditor
cd CodeEditor
git submodule update --init --recursive
```
Open android studio on that project (you can choose to open studio on a specific subproject also).<br />
Then any modification maid to a module is seen by other modules live.

### Explanations
CodeEditor build system resolve locally modules when you build from the root:<br />
e.g. ```implementation 'io.github.ReleaseStandard.CodeEditor:editor:23.28'``` will turn into ```implementation project(':editor')```, <br />
```implementation 'io.github.ReleaseStandard.CodeEditor.editor:model:23.28'``` will turn into ```implementation project(':editor:model')```.<br />
If you go into a module e.g. editor/ dependencies are resolved from the central repository.
