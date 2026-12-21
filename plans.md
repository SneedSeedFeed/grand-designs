Main goal: You kinda reach the 1500s in a game of PoD as a vampire and don't have much left to do. You've probably squashed the inquisition, might have become a 3rd gen, and definitely have a stable empire. Grand designs should add more to do at or around that point, "plot device" tier vampire BS and quite frankly a healthy dose of mary sue-ing because if you hit 3rd gen you've earned it.

Hun/P'o split (salvaged from journey-to-the-east since I didn't like the rest of the mod):
- Synopsis: Like the two saulots theory, you split your Hun and P'o across two bodies. If you continue as the Hun, you have golconda (or a golconda-like effect) with only non-impulsive personality traits but your P'o seeks to destroy you. If you play as a P'o it's like a new game plus, you get some benefits of being split but none of the buffs the NPC version would get.
- Requirements to start: Have achieved Hun and P'o (duh)
- Research (have low gen blood sorc on retainer or yourself then grab useful books) -> Gather power (low gen blood sorc) -> Ritual -> Spawn nemesis
- Ritual ideas:
	- Saying too much about the mechanics might risk contradicting lore too much, but saying nothing is lame. Require a sacrifice, drain their blood into a prepared ritual cup, eat the entire body in one sitting then wash it down with their blood, the P'o/Beast then tears itself out of your stomach (think Alien for the kinda reproductive horror aspect here). Make it clear that the P'o half is not a wight, but your beast without you, you look into its eyes and see your own past impulses reflected (add a line for lasombra doing this maybe too) it has maintained intelligence and communication.
	- That's the only developed one for now lol. Vicissitude + blood sorc to shape a body in your image and make it compatible for part of your soul/vitae, then doing a special embrace is kinda plain but thought I would note it.
- Hun 
	- gains "golconda" named "Hundred Clouds" in quotations since lore-wise it won't be a real golconda.
	- basically continues where the player left off, with their crimes and impulses taken by the p'o
- P'o 
	- gains some kind of azhi dahaka-esque trait
	- is a landless copy of the player with impulsive personality traits, with pressed claims on everything the player owns
	- is made a nemesis of the player
	- can be played
	- if is left as an npc instead:
		- Goal is for the P'o to zero to hero itself and be the player's nemesis
		- Camp is moved as far away from the player as possible to give a buffer zone, with weak claims on surrounding counties.
		- Gets a number of buffs
			- Full ashen grandmaster track (mainly for a ready-made MaA cost buff)
			- Becoming landed grants the conqueror trait
			- Cash injection so they can afford men at arms. I would rather not give them special MaA like the inquisition spawn gets if possible, since I want the P'o's growth to feel organic and be sustainable. 
		- Yearly pulse makes sure they're scheming against the player if possible (diplomacy range willing?)
- If one of the two diablerises the other, secret interaction occurs. Time apart helped understanding, the player's personality is restored and they achieve true golconda. Balance is the one true path and all that from the KotE book.
- Technical deets:
	- Need to store personality traits for later to implement reunion
	- Hun and P'o will be made leveled tracks on the trait, set to 100 via on_trait_gained (added in 1.20 iirc)

Wraithin' it up (come up with a cool name later):
- Synopsis: You're a big boy necromancer and you really want to jack the wraith's swag. You use your undead body as a vessel for a wraith and build up a realm for neck-romancing necromancers. I have realised this could sound a lot like the giovanni's stuff potentially, which it is not. Tearing down the shroud would be one of those "we cannot represent this new world in the confines of CK3 + PoD, you win" scenarios like bane mummies can do, this is more of a local bending of the rules. Thinhk a big extension of V5's Host Spirit ceremony.
- Requirements to start: Big necromancer skills. Some mix of low generation and lots of perks obtained (not all since acquiring all necromancy trees/paths would be a pain).
- Process:
	- Research. Grab useful necromancy resources, maybe useful allies too but in this one the player is notably expected to be the best or most ambitious necromancer around. Your character's basic hypothesis is that as an undead, a vampire's body could be made a suitable host for a wraith. The problem with stuffing a wraith inside you is they don't tend to stick around and you want a permanent buddy to act as an extension of yourself.
	- Initial experiment. You think you can pull it off, getting a stray wraith to hitch a ride inside your body without giving it any actual control then using its presence as a springboard for greater understanding of necromancy. You do the ritual, it goes well but still fails. The wraith inside you escapes but you manage to salvage some useful learning. I initially wanted to go with gaining 1 arcanoi here but I don't think I can fit that with the flow of the actual decisions so instead you gain a modifier that grants:
		- Learning
		- % or base necromancy lifestyle xp
		- % monthly piety
	- Research phase 2? I don't want to make this too long if I add this since it would be the same as phase 1. You work out a way to keep that wraith in your guts. Sadly doing it is really damn hard, and you need to set up a specialised haunt to act as a fetter to keep it stable.
	- Phase 2, preparing a fetter. You mark a county/duchy (idk which the game allows) for the site, like clearing grounds for a legendary building in base game. It costs some amount of development/prosperity (maybe 10 levels) plus prestige and gold (plus upkeep of each) and grants:
		- Reduced general opinion because you're so gross and stinky making weird necromancy dungeons like a D&D villain.
		- Increased lifestyle xp by %.
		- Increased BASE necromancy lifestyle xp
		- Weaken the shroud in the area
		- Improved umbra sense + aptitude
	- Phase 3, you have the ritual prepared and the fetter ready. Sadly all your fumbling about with trying to bring a wraith over for permanent residency in the skinlands is getting knickers twisted with the folks downstairs, and the Order of Acherontia Styx want you. Sort of like the spell of life story, this results in them trying various ways to stop you:
		- Initially they try the easy way, turning some jealous kindred against you in exchange for some boons from beyond the shroud. This results in an intrigue duel, where you can pay prestige for an easier roll (signifying you paying some of the assailants off with favours of your own)
		- Then they stir up a local militia to defile the haunt. They're just petty mortals so you could: whip up some mortal rabble of your own (martial check), pay them to screw off, or (lightly) breach the masquerade to turn them back.
		- Finally they decide to cut out the middle man and just go right for you. Prowess duel, maybe even directly via the duel system. If going with the duel mechanic: check wraiths have combat moves and make sure our foe has them, else I can rely on the risen disciplines they can have.

Reclaiming the inheritance (better name needed):
- Synopsis: You're a maeghar, which means you suck. No clan, no bloodline, you are basically just a fae genetic caitiff. If the caitiff get to form a bloodline as a decision in PoD, why not maeghar?
- Requirements to start: Gen 5 or lower maeghar. Master of mytherceria (since you'll be stealing some knowledge) and maybe high level blood sorcery since it's great for handwaving lore. Ur shulgi can wake up and delete a blood curse with blood sorcery so I think it's perfect tool here.
- Process:
	- Research phase, it's just an easy first place to go. Find useful materials in order to understand what you'll be doing. Maybe this will include having to grab yourself some fae (assuming you're on the relevant bookmark) to understand what you lost.
	- Ritual. Should have a HIGH prestige cost plus requiring maxed out fame, should have similar requirements to caitiff making their own bloodline plus more. This is two steps compressed into one. It is the ritual to reacquire the fae arts you lost access to (regardless of if you knew any pre-embrace) by doing some blood sorcery + mytherceria bs I haven't thought of yet to take the knowledge of the fae and make it compatible with your vitae. Additionally it is showing off your new ritual to all your cool vampire friends (hence prestige cost) to show that you're a true blue bloodline now.
- Rewards, this gets a dedicated section cuz I think there's a lot of moving parts here.
	- you become a bloodline that may only embrace kinain/changelings with mytherceria, blood sorcery and a new discipline you create.
	- new discpline:
		- Name?????? Enigmatica is the only one I've come up with so far.
		- Like a mytherceria 2. I think it would more directly copy powers of the fae. It's a direct adaptation of their knowledge, created deliberately with the benefit of hindsight from the kiasyd.
		- Shouldn't overlap with existing disciplines too much ideally. I think the process of making it would be finding a selection of things that fae can do that vampires can't and working from there.
		- Depending on how expansive it is, might need a lot of side-tracks (like valeren and the elder perks of vicissitude) instead of one line of progressively stronger perks.
		- Equivalents to noble arts should be nearer the elder tier?
	- If you are a generation 3 vampire, performing the ritual should form a clan instead of a bloodline:
		- You get a clan curse. You may only embrace the fae-blooded (maybe make embracing any other just produce caitiff or kill them), you suffer from banality (restored by taking glamour from fae? maintaining a stagnant being like a vampire with fae power should be inherently destructive IMO.), you are weak to cold iron and the breaking of an oath (alliances) results in a massive gain of banality.
		- Punishment for banality:
			- You become a maeghar, losing all access to fae abilities and perhaps even forgetting mytherceria.
			- Could also be torpor or final death if that's too hard or I'm feeling boring.
		- Banality will require overriding the fae maintenance to make sure our vamp doesn't suffer too hard. Will use the existing banality trait.
		- Clan get inherent umbra dreaming access, plus some umbra sense + aptitude (same amount as true fae?) to help make up for their expansive clan curse
		- Clan get limited access to fae arts.
			- Start with random realm arts, maybe 2 of them?
			- Start with random common art
			- Chance of starting with a noble art, higher chance at lower generation?
			- If you have advanced mytherceria, or maybe the "Steal the mind" perk from it, you may rip the knowledge of an art from an imprisoned fae.
				- Inanimae arts, "slivers", should also require advanced protean to signify that the vampire is a master of changing their form just because I think that would be a fun tidbit

more to come hopefully