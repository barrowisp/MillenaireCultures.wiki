see `...\.minecraft\Milleners\mods\millenaire\cultures\byzantines\namelists`, `...\.minecraft\Milleners\mods\millenaire\cultures\indian\namelists`, `...\.minecraft\Milleners\mods\millenaire\cultures\inuits\namelists`, etc

If you neglect to provide a name for an entity, the mod will complain, as null isn't allowed.
So you MUST have a file that the mod recognizes as a list of names for villages: villages.txt
You can have just 1 name in there, or a symbol, but you can't leave the file blank, or leave the part after "name=" blank, or delete the "name=" line.

You must have a file(s) that the mod recognizes as a list of names for villagers, but it appears that the namelist file can be named anything.  Within the villager's own file, you will designate which namelist to use.  So inside viking_hunter.txt you could put "viking_woman_names" as the value of firstnamelist, or put "feminine_viking_names" or "ancient_scandinavian_women" or whatever.