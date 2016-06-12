# Automatic extension loading

**Note: this is placeholder functionality: this feature aims to be compatible with the upcoming functionality described in [this thread](http://www.beamng.com/threads/mods-improvements.26339/), and will be removed as soon as that is released.**

bnse will automatically load (`require`) any Lua file in "lua/vehicle/extensions/auto/" into the vehicle Lua. Take note: they will be `require`d before any other file, including official ones. This means you can't access the fire, ai, electrics or any other module when the file is first executed.

Quickly after initialising all systems, however, the game will call the `onInit` event, so you can expose that to initialise your own mods. Because the game already automatically loads Lua files from "vehicles/vehicle_name/lua", you can drop Lua files there to load vehicle-specific settings. These are loaded after the files in "lua/vehicle/bnse/", so you can initialise a global settings object that is then overridden by the vehicle-specific ones.