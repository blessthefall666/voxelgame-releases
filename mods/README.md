# Mod index

`index.json` is the list the game's mod browser (title screen > Mods... > Browse mods...) shows. Only
**content mods** belong here: blocks, items, recipes, creatures, textures and sounds as JSON, PNG and OGG.
The game refuses to install a zip holding anything else (a DLL, a script) or a `modinfo.json` with an
`assembly`, so nothing installed from the browser ever runs code.

To list a mod:

1. Zip the mod's folder (the one with `modinfo.json` in it). The zip may hold the files at its top level
   or inside that one folder. Keep it under 32 MB.
2. Put the zip here as `mods/<id>-<version>.zip` (or anywhere on https).
3. Add an entry to `index.json`: `id` (as in its modinfo.json: lowercase letters, digits and `_`),
   `name`, `version`, `author`, `description`, `download` (https), `size` in bytes, and `sha256`
   (`sha256sum file.zip`). The game checks the hash before installing, so a changed zip needs a new entry.

Players get the new list the next time they open the browser.
