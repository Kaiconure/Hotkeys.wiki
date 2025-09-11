***Notice: When upgrading to 1.0.4 from 1.0.3, you can safely ignore overwrite errors for hotkeys_native.dll. No DLL changes were made between these versions.***

## Important
Hotkeys depends on the the `send` addon, which must be both installed and active on all toons. This is available directly from Windower.

<p align="center">
  <img alt="The send addon in Windower" src="https://github.com/user-attachments/assets/82301d4d-512b-4b52-8fea-56ad9a80bdec" />
</p>

Once you've got it installed and active, you can proceed to the installation steps.

## Installation steps
1. Download the versioned Hotkeys ZIP file from the latest [release](https://github.com/Kaiconure/Hotkeys/releases).
2. Copy the above ZIP file into your `Windower/addons` folder.
3. If you already have Hotkeys installed and active in-game, you will need to unload it. Run this command on one of your toons:

```
//send @all lua unload hotkeys
```

> **Note** This step is required because Hotkeys uses a native C++ DLL, which cannot be overwritten while loaded. Unloading the addon across all toons allows Windower to release the DLL.

5. Extract the ZIP file directly into your addons folder. Depending on your unzip tool, you would use an option such as _Extract here..._ rather than _Extract to Hotkeys-1.0.3..._

> **Note** If you get overwrite errors, you likely _still_ have Hotkeys loaded somewhere. Be sure you ran the unload command mentioned in step #3 above. Also, check if you have active FFXI windows that are at the character selection screen or similar. Either finish logging in on those windows and re-run the command, or run `lua u hotkeys` in the respective Windower console(s).

6. Return to one of your characters, and run the following command to reload Hotkeys across all signed in toons:

```
//send @all lua reload hotkeys
```

7. Consider adding the following command to your `scripts/init.txt` file to ensure that Hotkeys loads automatically with Windower:
```
lua load hotkeys
```
8. Enjoy!

