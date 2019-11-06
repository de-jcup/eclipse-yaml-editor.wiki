# About
![Yaml Editor Banner Image](https://github.com/de-jcup/eclipse-yaml-editor/blob/master/yamleditor-plugin/icons/yaml-editor-logo.png)

This plugin is just a simple eclipse editor for [YAML](http://yaml.org/spec/1.2/spec.html) files. 
The editor is available at https://marketplace.eclipse.org/content/yaml-editor

# Features:
- Fast and small
- Validation  
  _(is done internally by embedded [snake yaml parser](https://bitbucket.org/asomov/snakeyaml) )_
- Outline + Quickoutline
- Support for Go Tempates (see [#76](https://github.com/de-jcup/eclipse-yaml-editor/issues/76#issuecomment-550085378) )  
  _When the editor finds a {{ it will recognize it as a Go template and tries to sanitize the go template parts into valid yaml so its still parseable and shows up errors._
_Also additional syntax highlighting will be provided._
- Sorting (ascending) of mappings (see [#56](https://github.com/de-jcup/eclipse-yaml-editor/issues/56#issuecomment-549190208) )
- Vertical Ruler which can be moved (F3)
- Simple code completion for existing words
- Entering a tab key will always result in no tab but (per default) 3 spaces (configurable)
- Syntax highlighting, colors can be customized, defaults for dark themes exist
- Comment toggling (CTRL + 7)
- Auto closing brackets
- Folding  
  _(can be turned on/off in preferences for new opened editors, or inside editor by context menu on ruler column)_
- Task support (`TODO`, `FIXME` or even custom tags...)
- Templates (contains already `TODO`, `FIXME` default templates)

# Why another yaml editor for eclipse?
There exists some other editors for eclipse for yaml but there were some issues which annoyed me
- One of them had an odd syntax highlighting beahviour (delayed)
- No vertical ruler (an important feature for myself)
- Tabs not allways surpresssed
- No code completion 

