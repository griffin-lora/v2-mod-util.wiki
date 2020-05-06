# Welcome to the v2-mod-util wiki!

NOTES:

Currently not available for MacOS but support will be coming soon.

Still very buggy, report all bugs [here](https://github.com/TrafficConeGod/v2-mod-util/issues)

## Setup Guide (For Windows)
Download and run the latest v2-mod-util executable from the [releases](https://github.com/TrafficConeGod/v2-mod-util/releases) page. That's it!

## Usage Guide
### Opening a Mod
Use the `open_mod <name>` command. Make sure the name you specified is the name of your mod folder.
### Province Ownership Maps
You'll want to create a folder for this. Put it anywhere on your computer then use the command `create_province_owner_map <path/to/your/folder>`. This command will generate a bmp file of province ownership. From there you can edit who owns which provinces by changing the color of each province. Once you are done, save the file (make sure it is upside down) and run the command `set_province_owner_map <path/to/your/province/owner/bmp>`. Then save your mod and in game it should have changed the province ownership to what you specified in the bmp file.
### Province Core Maps
Works similarly to province ownership maps however you'll have to specify a core layer. Core layers are any whole number greater than one. They work like layers in image editing software. Example: The Rhineland has cores from Prussia, Germany, and Rhineland. Each of these cores are on different layers. Prussia's cores are on layer 1, Germany's cores are on layer 2, and Rhineland's cores are on layer 3.