Plugin Development
__________________

Let me start by saying that this page is a work in progress.  If you have trouble developing plugins,
_please_ ping me in [vidar's gitter chat](https://gitter.im/nelsam/vidar).

A follow-up to that: Vidar's plugin support is also fairly new and not quite polished yet.  If your
plugin requires extra functionality within vidar to work well, please ask me about it.  It's always
possible that I just haven't quite finished something.  Failing that, I am happy to accept pull
requests.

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
[`bind.Bindable`](https://godoc.org/github.com/nelsam/vidar/commander/bind#Bindable).  This just
tells vidar the name of your bindable, for use in both menus and manual methods of calling it.

## Hook, Command, or Op?

Once you've implemented `bind.Bindable`, it's time to decide what your type does.  I advocate for
doing very little in any given `bind.Bindable` - it's better to tie multiple very small types
together than have one large type that other types will struggle to work with.

Essentially, there are a few major types that you can implement.  Ops are actions triggered
against vidar, Hooks are things that trigger off of Ops, and Commands are Ops that are
explicitly executed by a user action (key bindings or menu buttons, usually).

One last thing to mention here is that anything language-specific should implement some sort of
language-specific `OpHook` that binds to the `open-file` hook and has a method matching
`FileBindables(filename string) []bind.Bindable`, so that it can skip binding language-specific
bindables to languages that the bindable doesn't support.

### Hook

At the time of this writing, `Hook` types are represented only by
[OpHook](https://godoc.org/github.com/nelsam/vidar/commander/bind#OpHook) and
[MultiOpHook](https://godoc.org/github.com/nelsam/vidar/commander/bind#MultiOpHook).  Generally
speaking, once you've implemented the methods required by `bind.OpHook` or `bind.MultiOpHook`,
you find the `Op` you want to bind to (e.g. `Save`), check out the types that it supports (e.g.
`BeforeSaver`), and implement the one you want to hook to.  An example from the official plugins
is [`goimports.OnSave`](https://godoc.org/github.com/nelsam/vidar/plugin/goimports#OnSave).  It
implements both `OpHook` and `BeforeSaver` to automatically format go code before a file is
saved.

### Op

Ops can implement [`Op`](https://godoc.org/github.com/nelsam/vidar/commander/bind#Op) or
[`MultiOp`](https://godoc.org/github.com/nelsam/vidar/commander/bind#MultiOp), depending on how
many elements of `vidar` the Op needs in order to execute.  Generally, if the Op needs to load
more than one thing (e.g. another Op *and* an Editor type), it should use `MultiOp`.

Ops will be sent to the [`Commander`'s `Execute`
method](https://godoc.org/github.com/nelsam/vidar/commander#Commander.Execute).  See that link
for additional documentation.

### Command

Commands must provide `vidar` with some additional information, including the menu name they
want to be under and their default key bindings, before `vidar` will allow them to be executed
by the user.  These additional methods are listed under the
[`bind.Command`](https://godoc.org/github.com/nelsam/vidar/commander/bind#Command) type.

Beyond that, Commands are free to implement basically any Op types, although there's a minor,
slightly weird caveat here:

If you're building a Command that you want to allow Hook types to bind to, I would highly
recommend making a separate Op that the Command will look up (either via the `MultiOp`'s
`Load` method looking for the other Op type or by requesting it from
[`Commander.Bindable()`](https://godoc.org/github.com/nelsam/vidar/commander#Commander.Bindable),
and then pass to `Commander.Execute`.  This is because you will inevitably want to provide
Commands that do variations on what the original Command did, but then Hooks that bind to your
Command will not be binding to the new Command.

I'm mentioning this because I've had to deal with it multiple times already.  An example: I
wrote a different Command to handle each type of caret movement, then decided to allow Hooks
to bind off of the caret moving.  That implementation ended up complicated - I had to extract
all movement of the caret out of the 10ish Command types I had and move it to a single Op
type that all of the Command types would execute.