* Download the zip file for your OS of the [latest release](https://github.com/alpha0010/terra-awg/releases)
  * Alternatively, build from source
* Extract the zip
* Edit `terra-awg.ini` (it is plain text) with any desired settings (leaving as defaults is fine, though consider at least changing the world name)
* Run `terra-awg` (`terra-awg.exe` on Windows)
  * This is a command line program, so it will only show a box with some text messages describing what it is currently doing
  * To see the messages, execute it from command prompt/powershell/terminal instead of double clicking on it
* After a couple seconds (depending on computer speed) new files should appear next to the above two mentioned files. Assuming all default settings, they should be:
  * `Terra_AWG_World.wld` - The new world file
  * `Terra_AWG_World-map.png` - Image preview of the map
* Copy the `*.wld` into the saves folder (on Windows, that is `<user>\Documents\My Games\Terraria\Worlds`)
* Launch Terraria
* The screen to choose what world to load should now have `Terra AWG World` (or whatever name was selected) as an option, this is the newly generated world

## Building from source
* Install a recent C++ compiler (official builds made with GCC and Clang; other compilers should work, but may need minor build fixes) and `make` utility
* Either clone the repository (for the latest, potentially untested, changes) or download a source archive of the latest release
* Run `make -j12` within the folder (`-j12` specifies compilation parallelism, feel free to increase/decrease the number to better match available CPU cores)
  * Note: if working with a cloned repo that has previously been built, consider first running `make clean` to avoid errors that can occur with partial builds
* The `terra-awg` binary should now be in the `build` folder
  * Executing it once will generate a default `terra-awg.ini` configuration file