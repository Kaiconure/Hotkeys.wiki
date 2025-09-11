## Installation
You can get the latest version of Hotkeys via our [releases page](https://github.com/Kaiconure/Hotkeys/releases).

## Overview
Hotkeys provides a C++/Win32 window manager feature, wrapped into an addon that can be run right out of your FFXI experience. It gives you a way to bind shortcuts to swap between your alts. It supports 30 unique shortcut slots, and it allows you to bind multiple characters to a single slot. This makes it extremely flexible. 

In the simplest case, you can bind two alts to their own hotkeys:

```
hk window set 1 Anakin
hk window set 2 Padme
```

This would set it up so you can switch between Anakin (slot 1) and Padme (slot 2) with `Win+Shift+1` and `Win+Shift+2`, respectively.

You can also bind multiple characters to a single slot. Let's say you have `Luke` and `Leia` both on the same account. You could run this command to bind them both to one hotkey:

```
hk window set 1 Luke Leia
```

Now, whenever you hit `Win+Shift+1`, the addon will go through the list of `Luke` and `Leia` and activate the window for the first one it finds. This gives you a way to actually tie hotkeys to *accounts* rather than characters.

You can use slot numbers from 0 to 29 (that's the 30 total). The range 0-9 (group 1) is bound to `Win+Shift+n`; then 10-19 (group 2) gets `Win+Alt+n`; and finally, 20-29 (group 3) gets `Win+Ctrl+n`. 

In these cases, the _n_ part is the last digit of the slot number. A bind to slot 5 would get `Win+Shift+5`. A bind to slot 14 would get `Win+Alt+4`. A bind to slot 29 would get `Win+Ctrl+9`.

> **Note** If you don't like `Win+Shift`, `Win+Alt`, or `Win+Ctrl`, check out our [[Window Manager Base Keys]] wiki which describes how to change the base keys assigned to each group.

You can run this command to view the assigned slots and their bindings in a human-readable way:

```
hk window show
```

You could then bind your other accounts to subsequent slots:

```
hk window set 2 Han Chewy
hk window set 3 Boba
```

These would result in binds to `Win+Shift+2` and `Win+Shift+3` respectively.

If you're not a fan of key binds, or just don't like my key binds, you can run commands directly. The same `Luke` and `Leia` setup we discussed above can be duplicated with this command:

```
hk window activate Luke Leia
```

This gives you a way to use whatever keys you want, or to possibly macro them into the game.