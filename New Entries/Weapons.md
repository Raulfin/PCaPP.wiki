# Adding support for mod added Weapons.
To add support for a weapon, the following information is needed.

1. Weapon Name.
2. Weapon EDID.
3. Weapon Material. Check the keyword on the weapon.
4. Weapon Type. Sword, Greatsword, Katana etc.
5. Is the Weapon Enchanted.
6. Is the Weapon required 'by' ANY quest. Quest reward weapons generally are not required for a quest. Some are a bit odd though, like Nettlebane.
7. Determine if the weapon is a Hero item or an Alternate item. Hero items are things like Aela's Shield, Conan's Sword, Andúril, etc. alternate items are things like Super Cool Sword. Hero = True, Alternate = False
8. Should random enchanted versions be made. Hero = False, Alternate = True
9. Should it be distributed. Hero = False, Alternate = True

With that info open `Weapons.xml`.

1. Create an entry in `weapon_material_bindings`;

		 <binding>
			<identifier>Material</identifier>
			<substring>Weapon Name</substring>
		</binding>
2. Create an entry in `weapon_type_bindings`;

		<binding>
			<identifier>Weapon Type</identifier>
			<substring>Weapon Name</substring>
		</binding>
3. If #5, #6 or #7 is true, create an entry in `reforge_exclusions`;

		<exclusion>
			<text>Info</text>
			<target>NAME</target>
			<type>CONTAINS</type>
		</exclusion>
What goes here can vary, the `<target>` can be `NAME`, `EDID` or `FORMID`*n1. The `<text>` is what the `<target>` checks for, and the `<type>` is how it is checked. `<type>` can be either `CONTAINS`, `STARTSWITH`, `EQUALS` or `EQUALS_IGNORECASE`.


4. If #5 or #8 is false and #6 or #7 is true, open `Enchanting.xml` and create an entry in `enchantment_weapon_exclusions`

5. If #9 is false open `LeveledLists.xml` and create an entry in `distribution_exclusions_weapon`. If the item is enchanted put it in the `distribution_exclusions_weapon_enchanted` section, otherwise put it in the `distribution_exclusions_weapon_regular` section.

6. Do this for each weapon in the mod.

## A few shortcuts, tips and tricks
Using EDID for exclusions is almost always easier than using item names. Most modders will use custiom EDID prefixes for every record in there mods, mine all use `Raul_Weap_` for weapons. Using that all items in the mod can easily be excluded with just 1-2 entries instead of dozens. This will also help keep the file size down and speed up parsing.
***
### Notes
**n1**`FORMID` is extremely rare and should almost never be used, I only use it for 1 item and only because the item had to be excluded and the name was the same as a common weapon.