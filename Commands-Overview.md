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
- `hk trust release`, `hk trust return` - Releases all summoned trusts. Accessed via the `Win+Shift+T` hotkey.
- `hk trust set <set-name>` - Sets your currently active set to `<set-name>`. If no set with that name exists, a new, empty set is created.
- `hk trust save [<set-name>]` - Identifies all trusts currently active in your party, and saves them to your current set. If a `<set-name>` value is specified, they will be saved to that set instead.
- `hk trust list [<set-name>]` - Lists all trusts in your currently active set. If a `<set-name>` value is specified, the trusts in that set will be listed instead.
- `hk trust delete <set-name>` - Deletes the set with the specified name. If the set is currently active, your `default` set will be activated. The `default` set cannot be deleted.
- `hk trust sets` - Lists all trust sets.

### Hotkeys
- `Win+T` - Calls all trusts in your current set. You must be the party leader.
- `Win+Shift+T` - Releases all trusts. You must be the party leader.

# Work in Progress 
This page is under construction.
