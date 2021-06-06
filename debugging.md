Logger.DEBUG control log outputs.<br />
You can act on it at runtine via Enable debugging logs.<br />
To enable debugging plugins (eg ExamplePlugin) you need to put Logger.debug=true at compile time.<br />
<br />
To verify that you've enabled debugging plugin, you can scale codeeditor, it should change the background to green if enabled.<br />
scripts/getprodcode can be used to completely remove Logger.debug() calls from the code base.