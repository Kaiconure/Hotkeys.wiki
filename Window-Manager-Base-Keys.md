As mentioned previously, the Hotkeys window manager supports three groups of ten hotkeys:

- **Group 1** - This includes slots 0-9, bound to `Win+Shift+n` where _n_ is the slot number.
- **Group 2** - This includes slots 10-19, bound to `Win+Alt+n` where _n_ is the last digit of the slot number. For example, slot #14 would be bound to `Win+Alt+4`.
- **Group 3** - This includes slots 20-29, bound to `Win+Alt+n` where _n_ is the last digit of the slot number. For example, slot #17 would be bound to `Win+Ctrl+7`.

You can view the [[Window Manager]] wiki for more specific details, but this page is about changing the default _base key binds_. This means that if you don't like `Win+Shift` for group 1, you can change it to something like `Alt+Shift`. 

You do this with the window manager "group key" command. But before we get into that, I'll give you a quick rundown of key binds in Windower.

There are five "modifier" keys, defined as follows:

- `^` represents the `Ctrl` key
- `!` represents the `Alt` key
- `@` represents the `Win` key
- `#` represents the `Apps` key
- `~` represents the `Shift` key

You can combine these together, so `!~` means `Alt+Shift` or `@^` means `Win+Ctrl`. If this is hard to remember, I have your back. Hotkeys will give you a reminder of the mappings by running this command:

```
hk window groupkey
hk win gk
```
The latter is a shortcut; you can replace `window` with `win` in any window manager command, and `gk` is equivalent to `groupkey`. The output should look something like this:

<p align="center">
  <img alt="Output of hk win gk" src="https://github.com/user-attachments/assets/7019bf3f-48f3-49dd-8120-053651ed20e2" />
</p>

Now, to actually change your keymapping, you'd use a command such as the following. Both are equivalent, but the latter uses the shorthand format.

```
hk window groupkey 1 !~
```

```
hk win gk 1 !~
```

This command tells the window manager to use `!~` -- which is `Alt+Shift` -- for group 1. From this point forward, that's what you'd use instead of `Win+Shift` for group 1.

You can run similar commands for groups 2 and 3, which allows for great control over what's comfortable for you.

## Caveats
- I don't recommend setting bare shift, alt, or control keys as your group key. This could interfere with macros, or even basic typing.
- You should *not* use the same keys for more than one group. Whichever group is loaded last will simply overwrite the keybinds of the previous group.

