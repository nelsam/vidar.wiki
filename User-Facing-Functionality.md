# How vidar handles user-facing functionality

I spent a long time trying to design a way of handling user-facing functionality in vidar that
is flexible without being too obtuse.  The short version of the story is that, after realizing
that multiple user-facing commands regularly need to trigger the same hooks (for example: paste,
cut, and key stroke events *all* needed to trigger the syntax highlighter to update), that we
need three core types (with one extra type that's a bit of an exception):

- Op: An operation of some sort.  Each op should modify the editor state in one way, and may
  provide ways to bind hooks to it.  They are not directly executable by the user, but are
  intended to be executed by other `bind.Bindable` types (typically a command or hook, but
  sometimes another op).  Ops should be the only types that directly change the state of vidar.
  Caret movement and location focusing (focusing a specific file or part of a file) are both
  examples of ops.
- Hook: A type that needs to trigger off of some non-keyboard event.  This is used to trigger
  functionality when the editor's state changes in some way, e.g. the focused file changes or
  the text changes.  Syntax highlighting for `go` is implemented as several hooks.
- Command: A type that is triggered directly by a user via either a key binding or a menu
  button.  Copy, paste, open-file, things like that are all commands.

Something to note: anything language-specific should implement some sort of language-specific
hook that binds to the `focus-file` op and implements the following type:

```go
// A FileBinder is a type that registers a list of commands
// on file open.
type FileBinder interface {
	// FileBindables returns the bindables that should be registered
	// for the given file.
	FileBindables(path string) []bind.Bindable
}
```

This is so that go-specific functionality won't be loaded when a ruby file is open, and
so on.

The last thing, about that sorta exception I mentioned earlier: input handling is sort
of an op, in a way.  It's a special type that is handled uniquely in vidar in the sense
that there can only be one binding of type `input.Handler` bound at a time, and *all*
user input will be passed through that.  Want to make vim-style key bindings?  Write
an input handler.  Here's the thing, though: the input handler will need to keep track
of key bindings and all sorts of other stuff.  If you're overriding vidar's input
handler, you're going to have a lot of work to do.  I'm happy to support you in any
way I can, but I'm not going to pretend it'll be easy.

### Op

Ops should be the only types that modify state within vidar, and they should only modify
state in one specific way each.  One op for moving the caret, one op for saving files,
etc.

Ops can implement [`Op`](https://godoc.org/github.com/nelsam/vidar/commander/bind#Op) or
[`MultiOp`](https://godoc.org/github.com/nelsam/vidar/commander/bind#MultiOp), depending on how
many elements of vidar the Op needs in order to execute.  Generally, if the op needs to load
more than one thing, it should use `MultiOp`.

### Hook

Hooks are functionality tied to changes in vidar's state.  They are triggered by other events
in the editor; things like the text changing or a tab being closed.  It's even possible to
trigger a hook when the user goes idle after a bout of typing (e.g. to load suggestions when
the user pauses).  Hooks shouldn't directly modify the editor's state, instead loading ops
and passing them to
[`cmdr.Execute`](https://godoc.org/github.com/nelsam/vidar/commander#Commander.Execute).

At the time of this writing, hook types are represented only by
[OpHook](https://godoc.org/github.com/nelsam/vidar/commander/bind#OpHook) and
[MultiOpHook](https://godoc.org/github.com/nelsam/vidar/commander/bind#MultiOpHook).  Each
hook will also need to implement any functionality required by the op that the hook is being
bound to.  An example from vidar's official plugins:
[`goimports.OnSave`](https://godoc.org/github.com/nelsam/vidar/plugin/go/goimports#OnSave).
It implements both `OpHook` and `BeforeSaver` to automatically format go code before a file
is saved.

### Command

Commands must provide `vidar` with some additional information, including the menu name they
want to be under and their default key bindings, before `vidar` will allow them to be executed
by the user.  These additional methods are listed under the
[`bind.Command`](https://godoc.org/github.com/nelsam/vidar/commander/bind#Command) type.

Similar to hooks, commands shouldn't alter vidar's state directly.  They should look for an op
and pass that to
[`cmdr.Execute`](https://godoc.org/github.com/nelsam/vidar/commander#Commander.Execute).