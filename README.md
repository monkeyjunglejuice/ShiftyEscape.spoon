# ⌨ Supercharge your SHIFT key: Hold it for SHIFT, tap it for ESCAPE! (macOS)

This is a must-have if you're on a MacBook and use your <kbd>esc</kbd> key often (like VIM or Evil Emacs users do).

### A more useful shift key

As Steve Losh points out in his [Modern Space Cadet](http://stevelosh.com/blog/2012/10/a-modern-space-cadet/#shift-escape) post, there are "keys you hold down to change how other keys behave, but that (usually) don’t do anything if you use them on their own" (e.g., <kbd>shift</kbd>), and there are "keys that you press and release but don’t want to 'repeat' as you hold them" (e.g., <kbd>escape</kbd>). "There are two [distinctly] different ways to use [these keys] and they’re each only useful in one of those ways. This means that we can *combine* them onto a single key without losing any useful functionality!"

With that in mind, we can teach the <kbd>shift</kbd> key to pull double duty:

- If <kbd>shift</kbd> is pressed and released in isolation, we can interpret it as <kbd>escape</kbd>
- If <kbd>shift</kbd> is held down and used in combination with another key, then we can let it provide the normal <kbd>shift</kbd> key behavior

## Installation

1. Install [Hammerspoon 1](https://www.hammerspoon.org/v1/) first (For plugins written in Lua).

2. Create the Hammerspoon directory and clone this repo:
```sh
mkdir -p ~/.hammerspoon/Spoons

git clone --depth 1 https://github.com/monkeyjunglejuice/ShiftyEscape.spoon.git ~/.hammerspoon/Spoons/ShiftyEscape.spoon
```

3. Put this in your `~/.hammerspoon/init.el`:
```lua
hs.loadSpoon("ShiftyEscape")
spoon.ShiftyEscape:start()
```

4. Reload your Hammerspoon config and never look for your <kbd>escape</kbd> again.

## Compatibility

This plugin is tested with:

- macOS Tahoe 26.7 and Hammerspoon 1.1.1
- macOS Sequoia 15.2 and Hammerspoon 1.0.0

## Credits

All credit goes to [@jasonrudolph](https://github.com/jasonrudolph) who wrote the initial version of this Hammerspoon plugin. I just changed the key used as <kbd>escape</kbd> from <kbd>control</kbd> to <kbd>shift</kbd>, because it's even better to reach than <kbd>control</kbd> mapped to <kbd>caps lock</kbd> on most keyboards.

Shout-out to [@arbelt](https://github.com/arbelt) and [@jasoncodes](https://github.com/jasoncodes) for the original implementation of this functionality.

This code is an adaptation of their work:
- <https://gist.github.com/arbelt/b91e1f38a0880afb316dd5b5732759f1>
- <https://github.com/jasoncodes/dotfiles/blob/ac9f3ac/hammerspoon/control_escape.lua>
