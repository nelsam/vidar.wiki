Vidar stores its settings in three config files (by default - plugins can store their settings in different files):

* `settings.toml`: Used mostly for font settings, right now.  Here's an example that tries to load a couple fonts I've come to like:
```toml
[[fonts]]
  Name = "PTM55F"
  Size = 12

[[fonts]]
  Name = "Inconsolata-Regular"
  Size = 12
```

* `projects.toml`: This is where vidar tracks the projects you've created (via the `add-project` command).  If you need to delete a project or change some project settings, this is where you'd go.

* `keys.toml`: Key bindings.  Any commands/plugins present in vidar on launch that do not have bindings in `keys.toml` will have their bindings written to this file.  This is so that you can easily view the defaults and make changes.