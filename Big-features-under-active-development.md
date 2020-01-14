Even when the main master branch may not be getting tons of updates, we usually have something bigger going on behind the scenes.  Right now, that boils down to:

## Language Server Support
I've been building a branch that can do some rudimentary things with language servers.  Side note: I am not fond of jsonrpc2.  Oh how I wish it was protobuf/gRPC.

Longer term, this will replace at least a few plugins.  It will keep track of available language servers, how to launch them, and methods for figuring out which language server should be used for each file that it opens.  Plugins will be rewritten to call on the current language server, and thus several go-specific features will be made more generic.

## gxui Decoupling and General Restructure

`gxui` has been pretty good to us, but being tightly coupled to any external library seems like a bad decision.  I've been gradually ripping the gxui bits out of stuff like the `editor.CodeEditor` type and moving them to specialized UI elements which do little more than draw things (well, and keep track of the data needed to draw things).

Logic that needs to interact with the UI are being converted to take those UI elements in as local interface types, both to keep everything decoupled *and* to make testing significantly easier.

Longer term, the core UI code will be isolated to its own type that will be overrideable.  Want to use Vidar, but prefer GTK+?  Write a plugin that wraps up GTK+ types in the style of our UI interface types.

This will also allow us to provide CLI UIs that are a literal drop-in replacement.