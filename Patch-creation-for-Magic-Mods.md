Making a PerMa patch for Magic Mods:  
`WIP: r1`

Spells should have the proper `xMASNESpellSneak` MGEF added with 0 area, duration and magnitude.  
***
Fire spells should have the proper `xMADESConflagrationEffect`, `xMADESFocusTheElementalistEffect`, `xMADESSigilOfFlameEffect`, `xMADESCradleOfFireEffect` MGEF added.  

`Conflagration` - 0 magnitude, 1 duration, 0 area  
`Elementalist` - 30 magnitude, 5 duration, area=main effect area  
`Sigil Of Flame` - magnitude=main effect magnitude, 5 duration, 0 area  
`Cradle Of Fire` - 100 magnitude, 0 duration, 0 area  
***
Frost spells should have the proper `xMADESFrostSlowEffect`, `xMADESPristineFrostEffect`, `xMADESFocusTheElementalistEffect`, `xMADESSigilOfIceEffect`, `xMADESChillOfDeathEffect` MGEF added.  

`Pristine Frost` - magnitude=66%(2/3) main effect magnitude, 0 duration, 0 area  
`Elementalist` - 30 magnitude, 5 duration, area=main effect area  
`Sigil Of Ice` - magnitude=33%(1/3) main effect magnitude, 5 duration, 0 area  
`Chill Of Death` - 100 magnitude, 0 duration, 10 area  
`Frost Slow` - 30 magnitude, 5 duration, 0 area  
***
Shock spells should have the proper `xMADESFocusTheElementalistEffect`, `xMADESArcaneConduitEffect`, `xMADESSigilOfThunderEffect`, `xMADESPrimordialThunderEffect` MGEF added.  

`Arcane Conduit` - magnitude=50%(1/2) main effect magnitude , 1 duration, 0 area  
`Elementalist` - 30 magnitude, 5 duration, area=main effect area  
`Sigil Of Thunder` - 0 magnitude, 0 duration, 0 area  
`Primordial Thunder` - 0 magnitude, 3 duration, 0 area  
***
Spell `cost` should be adjusted to PerMa values (values are rough):  
	`00-Novice`: 15-1 duration Conc | 45-864000 duration Self-buff | 29-0.5 range touch  
	`20-Apprentice`: 37-no duration-no area FF | 40-20range Rune  
	`40-Adept`: 69-no duration-10 area FF | 79-60dur cloak | 57-no duration-no area  
	`65-Expert`: 110-no duration-no area FF | 22 | 37-1 area Conc  
	`90-Master`: 51-1 area Conc | 136-6dur FF  
***
Spell `magnitude` should be adjusted to PerMa values (values are rough):  
	`00-Novice`: 12-1 duration Conc | 0-864000 duration Self-buff | 35-0.5 range touch  
	`20-Apprentice`: 33-no duration-no area FF | 30-20range Rune  
	`40-Adept`: 40-no duration-10 area-no area FF | 10-60dur cloak  
	`65-Expert`: 100-no duration-no area FF | 5 | 15-1 area Conc  
	`90-Master`: 50-1 area Conc | 136-6dur FF
***
Scripted spell cost/mag should be adjusted as needed.
***
Key:  
FF - Fire and Forget  
Conc - Concentration  