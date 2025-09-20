A quick refresher on how command line documentation works:

- Anything in angle brackets, such as `<your-name>`, is a placeholder. It should be replaced with an appropriate value based on the text found within the placeholder. If your name is Bob, then `<your-name>` would be replaced with `Bob`.
- Anything in square brackets, such as `[show-love]`, is optional. The documentation will describe the default behavior to expect when an optional value is omitted. Something like _If show-love is not specified, you will stare awkwardly toward the ceiling until the conversation comes to a close_.
- Anything separated by the vertical bar, `|`, represents a list of possible alternatives. So `show-love|show-ambivalence|show-anger` means you need to pick any one of the three reactions. 

These rules can be combined. It's possible to have optional placeholders, such as `[<your-name>]`. In this case, you _could_ specify `Bob` if you wanted to, but it's not necessary. 

Similarly, `[show-love|show-ambivalence|show-anger]` means you can _optionally_ pick from one of the three reactions.

## Gear
Gear commands allow you to manage named sets of gear. Unlike other command categories, _gear sets are job-specific_. This means that you can have sets named `battle`, `casting`, `weapon-skill`, and so on, for each job on a given character.

> **Important** Gear commands are not currently able to distinguish between different flavors of augment on the same base item. This has been solved in my other addons, but I have not yet ported that over to Hotkeys. It will be made available in a future update.

### Commands
- `hk gear current` - Shows all of your currently equipped gear. This will output up to 16 lines of formatted text (empty slots will still be shown).
- `hk gear equip <set-name> [save-tp]` - Equips all gear from the specified set name. The `save-tp` flag is optional, and if specified then any swap that would reset TP will be skipped (no `main`, `sub`, or `ranged` slot changes will happen).
- `hk gear save <set-name>` - Saves all of your currently equipped gear to a set with the specified name. If the set already exists, it will be overwritten. Remember that sets are job-specific, your `battle` set for WAR will not interfere with (or overwrite) your `battle` set for SAM.
- `hk gear sets` - Lists all gear set names saved for your current job.

### Hotkeys
_None configured_

## Mounts
Mount commands allows you to manage a list of favorite mounts, which can then be called forth via hotkey.

### Commands
- `hk mount add <mount-name>` - Adds a mount to your favorite mounts list. For example, `hk mount add Tulfaire`. Note that if the mount name has whitespace, it will need to be enclosed in double-quotes. For example, `hk mount add "Noble Chocobo"`.
- `hk mount list` - Shows your full list of favorite mounts.
- `hk mount remove <mount-name>` - Removes a mount from your favorites list. For example, `hk mount remove "Red Crab"`.


### Hotkeys
- `Win+M` - Mounts a random favorite if idle; unmounts if already mounted.
- `Win+Shift+M` - Similar to `Win+M` above, but applies to all logged in alts on your computer.

## Trusts
Trust commands allow you to manage named sets of trusts that can be easily called to your aid.

### Commands
- `hk trust call [<set-name>]` - Calls all trusts in your currently active set. If a `<set-name>` value is specified, all trusts in _that_ set will be called instead. Accessed via the `Win+T` hotkey.
- `hk trust release` - Releases all summoned trusts. Accessed via the `Win+Shift+T` hotkey.
- `hk trust set <set-name>` - Sets your currently active set to `<set-name>`. If no set with that name exists, a new, empty set is created.
- `hk trust save [<set-name>]` - Identifies all trusts currently active in your party, and saves them to your current set. If a `<set-name>` value is specified, they will be saved to that set instead.
- `hk trust list [<set-name>]` - Lists all trusts in your currently active set. If a `<set-name>` value is specified, the trusts in that set will be listed instead.
- `hk trust delete <set-name>` - Deletes the set with the specified name. If the set is currently active, your `default` set will be activated. The `default` set cannot be deleted.
- `hk trust sets` - Lists all trust sets.

### Hotkeys
- `Win+T` - Calls all trusts in your current set. You must be the party leader.
- `Win+Shift+T` - Releases all trusts. You must be the party leader.

## Window Manager
Window manager commands are designed to assist you in managing multiple alts on the same computer. Notably, you can set up hotkeys to switch from one named alt to another.

There are 30 slots, separated into three "groups". Slots 0-9 are group 1 and are bound by default to `Win+Shift`. Slots 10-19 are group 2, and are bound by default to `Win+Alt`. And finally, slots 20-29 are group 3 and are bound by default to `Win+Ctrl`.

The window manager provides a _lot_ of options, so there's a specific page for it [here](https://github.com/Kaiconure/Hotkeys/wiki/Window-Manager). The following is just an overview of the specific commands that Hotkeys provides.

### Commands
- `hk window activate <alt-name-list>` - Activates the FFXI window associated with the first matching alt name from the list. This command is _generally_ designed to be used indirectly via group keys (see below), but it's provided here in case you want to bind/macro your own sets.
- `hk window groupkey <group> <base-keys>` - Allows you to set the base keys assigned to the given group (1, 2, or 3). This should be one or more of the "Supported Modifiers" listed on the main [Windower input documentation](https://docs.windower.net/commands/input/#bind--keyboard_bind) page. For example, running `//hk window groupkey 1 !~` would assign `!~` (`Alt+Shift`) to group 1.
- `hk window reset` - Unassigns all slots.
- `hk window set <slot> <name-list>` - Assigns the specified name(s) to a slot. For example, `//hk window set 3 Luke` or `//hk window set 19 Han Chewy`.
- `hk window show` or `hk window list` - Lists the slot number, key bind, and associated names for each assigned slot.
- `hk window unset <slot>` - Unsets (unassigns) the specified slot number.

### Hotkeys
- `Win+Shift+n` - Switch to the _n-th_ window from group 1. The base hotkey (`Win+Shift`) can be overridden with the `groupkey 1` window manager command.
- `Win+Alt+n` - Switch to the _n-th_ window from group 2. The base hotkey (`Win+Alt`) can be overridden with the `groupkey 2` window manager command.
- `Win+Ctrl+n` - Switch to the _n-th_ window from group 3. The base hotkey (`Win+Ctrl`) can be overridden with the `groupkey 3` window manager command.

## Miscellaneous
### NPC Activation
You can have every alt on your computer activate the same NPC as your main at once. To do so, have any one of your characters target the NPC/door/homepoint in question, and hit `Win+Shift+A`. This will cause every alt within range to activate that target together.