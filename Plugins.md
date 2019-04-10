# Plugins

Plugins are an experimental feature currently under development.

The main idea is to divide the "pipeline" of bone and skeleton creation into "phases" and give the chance to external developers to put themselves in the middle and add custom feature to each phase.

This should be achieved, on MacOS, by compiling a custom framework that links against MurrayKit.

We've developed our first plugin, the "XCodePlugin", that embeds each file resolved by bones into an XCode projects (by adding it to a specific target). We've hit some technical limitations, so currently the XCodePlugin is **already embedded into Murray's source code**. 

To use a plugin, you should put values inside `pluginData` field in `Bonespec.json`. It's a "free" key-value object.

For XCodePlugin, just add a `targetNames` array to `pluginData`. If you have a target in your app that is named "MainApp", you should have `targetNames: ["MainApp"]`, and that bone will automatically appear in your XCodeProject

Note: please install `gem install xcodeproj` to use the xcode plugin. It's included in every cocoapods installation.