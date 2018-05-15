Plugin Development
__________________

Let me start by saying that this page is a work in progress.  If you have trouble developing plugins,
_please_ ping me in [vidar's gitter chat](https://gitter.im/nelsam/vidar).  I want plugin development to be as painless as possible.

A follow-up to that: Vidar's plugin support is also fairly new and not quite polished yet.  If your
plugin requires extra functionality within vidar to work well, please ask me about it.  It's always
possible that I just haven't quite finished something.  Failing that, I am happy to accept pull
requests, and I might even be able to find time to implement new features.

## The Bindables Function

Probably the best place is [the godoc page for vidar's plugin
package](https://godoc.org/github.com/nelsam/vidar/plugin).  The package documentation explains this,
but in summary: write a function in your plugin's `main` package with the signature:
`Bindables(command.Commander, gxui.Driver, gxui.Theme) []bind.Bindable)`.  Note that I hope to
gradually remove our reliance on gxui, so there's a reasonable chance that you will need to change
that at some point in the future.  However, I'll have some overlap time (at least one minor version
with support for both signatures before releasing a major version dropping the old one) before that
happens, so don't worry too much about it.

## The bind.Bindable Type

The basic type that all bindables (what your `Bindables` function returns) must implement is
[`bind.Bindable`](https://godoc.org/github.com/nelsam/vidar/commander/bind#Bindable).  This tells
vidar the name of your bindable, which will be used throughout vidar.

Note that plugins cannot have duplicate names, so pick something unique!

## Make your `bind.Bindable` type(s)!

See the [[User Facing Functionality]] page for details about the available types.  You may implement
any number of those, and plugin architecture should usually follow a similar pattern to the
command architecture in vidar, itself.  There's a decent chance that someone will want to expand
on your functionality, and providing similar architecture will help make that easier.

The big exception to this is dependencies: commands that are at the core of vidar don't have to
worry _as much_ about their import graph, because they are built into the vidar binary.  However,
plugins most definitely do.  I'm putting the details in another paragraph because I can't put
enough emphasis on this.

*IMPORTANT*: Any dependency that your plugin imports which vidar *also* imports will force you to
rebuild your plugin whenever vidar's version of the dependency changes.  This makes vendoring
really complicated.  If you import `cobra` and vidar is also using `cobra`, then your plugin and
vidar must be built with the same version of `cobra` or vidar will be unable to load your plugin.

This sucks.  I know.  After I realized this, I started decoupling everything I could, and I've
been trying to make packages in vidar that are mostly static to use as return types and whatnot,
so that plugins can make local interface types rather than importing vidar directly.

Long story short: try to import very few things, and if you're having trouble with a common
dependency, please ping me directly.  We'll try to work something out.