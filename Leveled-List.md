PaMa distributes all mod-added spell tomes and weapons on specific places. This file
is used to block this function if needed.


    <distribution_exclusions_spell_tome>
		<distribution_exclusions_spell>
			<distribution_exclusion_spell>Undistributable Spell</distribution_exclusion_spell>
		</distribution_exclusions_spell>
		
		<distribution_exclusions_book>
			<distribution_exclusion_book>Power of the Elements</distribution_exclusion_book>
		</distribution_exclusions_book>
		
		<distribution_exclusions_list>
			<excluded_list_editor_id>CWSoldierImperialGear</excluded_list_editor_id>
			<excluded_list_editor_id>CWSoldierImperialGearNoTorch</excluded_list_editor_id>


			...
		<distribution_exclusions_list>
    </distribution_exclusions_spell_tome>
	
---> This block deals with spell tomes.

	distribution_exclusion_spell excludes tomes whose spell's name exactly matches the provided string.
	distribution_exclusion_book excludes any spell tome whose name contains the provided string.
	
	The values in distribution_exclusions_list exclude certain leveled lists from being touched. Since lists
	have no displayed names, it works based on editor ids. Don't bother if you're not a modder.
	
	
		
	<distribution_exclusions_weapon>
	
		<distribution_exclusions_weapon_name>
			<distribution_exclusion_weapon_name>Glass Bow of the Stag Prince [Shortbow]</distribution_exclusion_weapon_name>
			<distribution_exclusion_weapon_name>Shiv [Dagger]</distribution_exclusion_weapon_name>
		</distribution_exclusions_weapon_name>
	
		<distribution_exclusions_list>
			<excluded_list_editor_id>CWSoldierImperialGear</excluded_list_editor_id>
			<excluded_list_editor_id>CWSoldierImperialGearNoTorch</excluded_list_editor_id>
			<excluded_list_editor_id>CWSoldierImperialGearNoTorchNoBow</excluded_list_editor_id>
			<excluded_list_editor_id>CWSoldierSonsGear</excluded_list_editor_id>
			<excluded_list_editor_id>CWSoldierSonsGear1H</excluded_list_editor_id>
			<excluded_list_editor_id>CWSoldierSonsGearNoTorch</excluded_list_editor_id>
			<excluded_list_editor_id>CWSoldierSonsGearNoTorchNoBow</excluded_list_editor_id>
			<excluded_list_editor_id>GuardGear</excluded_list_editor_id>
			<excluded_list_editor_id>PenitusGear</excluded_list_editor_id>
			<excluded_list_editor_id>PenitusGearWithBow</excluded_list_editor_id>
		</distribution_exclusions_list>
	
	</distribution_exclusions_weapon>
	
---> This block deals with weapon distribution.

	distribution_exclusion_weapon_name excludes weapons whose name exactly matches the provided string.
	
	Just as above, distribution_exclusions_list excludes certain leveled lists from being touched.WIP