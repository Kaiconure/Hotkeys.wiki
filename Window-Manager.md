## Installation
You can get the latest version of Hotkeys via our [releases page](https://github.com/Kaiconure/Hotkeys/releases).

## Overview
Hotkeys gives you a way to bind shortcuts to swap between your alts. It supports 30 unique slots, and it allows you to bind multiple characters to a single slot. This makes it extremely flexible. 

Why bind multiple characters to a single slot? Let's say you have `Luke` and `Leia` both on the same account. You could run this command to bind them both to one hotkey:

```
hk window set 1 Luke Leia
```

Now, whenever you hit `Win+Shift+1`, the addon will go through the list of `Luke` and `Leia` and activate the window for the first one it finds. This gives you a way to actually tie hotkeys to *accounts* rather than characters.

You can use slot numbers from 0 to 29 (that's the 30 total). The range 0-9 is bound to `Win+Shift+n`; then 10-19 gets `Win+Alt+n`; and finally, 20-29 gets `Win+Ctrl+n`. 

This will sound a bit confusing, but `n` in the above examples represent the **last digit** of the bind slot. So a bind to 14 would get `Win+Alt+4`. A bind to 29 would get `Win+Ctrl+9`. Sorry for the confusion, but you can run this command to view the bindings in a human-readable way:

```
hk window show
```

This is basically a C++/Win32 window manager wrapped into an addon that can be run right out of your FFXI UX.