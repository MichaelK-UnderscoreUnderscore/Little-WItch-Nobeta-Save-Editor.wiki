0x0014 - Difficulty: 0 Standard; 1 Advanced

0x000C = Region:
	00 - 地下城 (Underground Castle) // Loads to Titlescreen?
	01 - Mysty Moon Forest - Okun Shrine
	02 - Okun Shrine
	03 - Underground Cave
	04 - Lava Ruins
	05 - Unknown // Loads to Titlescreen?
	// Higher seems to be same as 05

0x0010 = Spawn Point in Region:
       (SP)(Re)
	00 (00) Titlescreen
	   (01) Game Start	(Cutscene)
	   (02) Entrance Hall	(Statue)
	   (03) goddess Statue	(Statue)
	   (04) Lobby		(Statue)

	01 (00) Titlescreen
	   (01) Game Start	(Cutscene)
	   (02) Central Hall	(Statue)
	   (03) Okun Shrine	(Statue)
	   (04) Dead End	(Statue)

	02 (00) Titlescreen
	   (01) Game Start	(Cutscene)
	   (02) Unknown		(Shortcut Door to UGC)	(Standing)
	   (03) Unknown		(Shortcut Door to OS)	(Standing)
	   (04) Unknown		(Entrance Door to Tania)(Standing)

	03 (00) Titlescreen
	   (01) Game Start	(Cutscene)
	   (02) Grand Gallery	(Statue)
	   (03) Unknown		(Tania Door)		(Standing)
	   (04) Unknown		(Shortcut Door to UGC)	(Standing)

	04 (00) 
	   (01)
	   (02) Secret Passage	(Statue)
	   (03) Unknown		(Shortcut Door to LR)	(Standing)
	   (04) Playground	(Monica Fight)		(Standing)

	05 (00) 
	   (01)
	   (02) Unknown		(Game Entrance)		(Standing)
	   (03) Underground Prison			(Standing)
	   (04) Unknown		(Entrance Door to Tania)(Standing)

	06 (00)
	   (01)
	   (02) Unknown		(Game Entrance)		(Standing)
	   (03) Region Entrance	(Standing)
	   (04) Unknown		(Entrance Door to Tania)(Standing)

	07 (00)
	   (01)
	   (02) Unknown		(Game Entrance)		(Standing)
	   (03) Region Entrance	(Other side of shroom)	(Standing)
	   (04) Unknown		(Entrance Door to Tania)(Standing)

0x0082 = Item Slots Count: Only 5-8 seem to have an effect, all others are treated as 4.

0x008A = Item Slot 1
0x008E = Item Slot 2
0x0092 = Item Slot 3
0x0096 = Item Slot 4
0x009A = Item Slot 5
0x009E = Item Slot 6
0x00A2 = Item Slot 7
0x00A6 = Item Slot 8
	00 - Empty
	01 - Primary Life Crystal (Restore 120 Health)
	02 - Primary Mana Crystal (Restore 120 Mana)
	03 - Life gem (HP Recvovers 100%, increases HP limit)
	04 - Magic gem (MP Recvovers 100%, increases MP limit)
	05 - 體力寶石 (Physical Strength gem) (SP回復100%、增加SP最大上限 (SP recovery 100%, increase SP maximum upper limit))
	06 - Expansion Bag ()
	07 - Empty (Dropable) / -Glitch Item- 
	08 - Empty (Dropable) / -Glitch Item- 
	09 - Empty (Dropable) / -Glitch Item- 
	0A - Empty (Dropable) / -Glitch Item- 
	0B - Empty (Dropable) / -Glitch Item- 
	0C - Intermediate Life Crystal (Restore 240 Health)
	0D - Advanced Life Crystal (Restore 360 Health)
	0E - Intermediate Mana Crystal (Restore 240 Mana)
	0F - Advanced Mana Crystal (Restore 360 Mana)
	10 - Empty (Dropable) / -Glitch Item- 
	11 - Inferior Life Crystal (Restore 50% Health with an increased curse value)
	12 - Inferior Magic Crystal (Restore 50% Mana with an increased curse value)
	13 - Primary Defense Crystal (Increase a little defense for a while)
	14 - Intermediate Defense Crystal (Increase defense for a while)
	15 - Advance Defense Crystal (Increase great defense for a while)
	16 - (Drop it on the ground to form a temporary area for minor mana regeneration)
	17 - (Drop it on the ground to form a temporary area for mana regeneration)
	18 - (Drop it on the ground to form a temporary area for major mana regeneration)
	19 - (Drop it on the ground to form a temporary area for minor health regeneration)
	1A - (Drop it on the ground to form a temporary area for health regeneration)
	1B - (Drop it on the ground to form a temporary area for major health regeneration)
	1C - Empty (Dropable) / -Glitch Item- 
	// Anything Past this seems to be just "Empty (Dropable) / -Glitch Item-"

0x00AA-0x00AD(float) = Soul Essence Count

=== Flags === // Flags seem to be saved as a binary, each taking up a full byte?
 
 (Stone Barrier 1) (one of, still need to test)
0x00C2
0x00c3

 (Stone Barrier Piercing)
0x00c4

 (Black Cat)
0x00c5

 (Secret Area Entrance Barrier Stone)
0x00ca

 (Secret Area Ledge Barrier Stone)
0x00ce

 (Secret Area Breakable Wall Counter Magic)
0x00cb

 (Secret Area Treasure Chest Counter Magic)
0x012d

 (Secret Area Treasure Chest Wind Magic)
0x012e

 (Secret Area Boss Barrier Stone)