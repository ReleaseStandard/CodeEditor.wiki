# Github actions
Each library is automatically builded on push.<br />
eg [language-java](https://github.com/ReleaseStandard/CodeEditor-language-java), build and tests are runned on each push.<br />
<br />
The [app](https://github.com/ReleaseStandard/CodeEditor-application) is under autobuild when a tag is pushed on the repo, then the apk is distributed on the github releases page.
# Versionning
In addition to commit system:
 - plugins got scheme major.minor (eg 1.0, 2.0, 2.3). major is the version of the core ([editor](https://github.com/ReleaseStandard/CodeEditor-editor)) compatible with. minor number is up to programmer.
 - [core](https://github.com/ReleaseStandard/CodeEditor-editor) got only a major number (eg. 1, 2, 3, 11) the latest working version.

