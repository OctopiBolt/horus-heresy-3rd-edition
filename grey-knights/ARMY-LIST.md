# Grey Knights — Liber Titan (homebrew HH3.0)

Version 0.14. Separate faction catalogue: [Grey Knights.json](../Grey%20Knights.json). Strike Squad, Interceptor Squad, Purgation Squad, Sanctic Breacher Squad, Brotherhood Terminator Squad Paladin Squad and Lord Paragon have approved profiles and are implemented. The remaining entries are a design roadmap, not playable entries yet.

| Role | Unit | Status |
|---|---|---|
| High Command | Named Grand Master (name TBD) | Planned |
| High Command | Lord Paragon (Master of the Paladin Order) | Implemented v0.9 |
| High Command | Grand Master | Planned |
| Command | Brother-Captain | Planned |
| Command | Brotherhood Champion (Purifier) | Planned |
| Command | Librarian (power armour) | Planned |
| Command | Librarian (Terminator armour) | Planned |
| Command | Senior Techmarine | Planned |
| Command | Grand Master in Nemesis Dreadknight | Planned |
| Command | Champion (power armour) | Planned |
| Command | Champion (Terminator armour) | Planned |
| Command | Chaplain (power armour) | Planned |
| Command | Chaplain (Terminator armour) | Planned |
| Troops | Strike Squad | Implemented v0.5 |
| Troops | Interceptor Squad | Implemented v0.2 |
| Troops | Sanctic Breacher Squad | Implemented v0.1 |
| Elites | Paladin Squad | Implemented v0.4 |
| Elites | Purifier Squad | Implemented v0.4 |
| Elites | Veteran Strike Squad | Planned |
| Elites | Veteran Interceptor Squad | Planned |
| Elites | Veteran Terminator Squad | Planned |
| Elites | Veteran Purgation Squad | Planned |
| Support | Brotherhood Terminator Squad | Implemented v0.3 |
| Support | Purgation Squad | Implemented v0.1 |
| War-engine | Grey Knights Dreadnought | Planned |
| War-engine | Nemesis Dreadknight | Planned |
| Heavy Transport | Land Raider | Planned |

## New Recruit
Add the custom GitHub data repository https://github.com/OctopiBolt/horus-heresy-3rd-edition in the game systems/data repositories settings; update data and select Horus Heresy 3rd Edition > Grey Knights. For initial testing use Unrestricted/Collection; integration into all Crusade detachments is not yet verified. No official faction catalogues were modified.

Strike Squad: 180 pts for Justicar + 4 Knights; additional Knights 35 each. Exactly one extra psychic power plus Aegis. Sanctic Bane adds +1 to Wound Tests against Malefic, improves existing Breaching/Shred thresholds by 1, does not increase Strength or grant missing rules. Sanctuary grants 2+ armour (not invulnerable) for current phase. In-app validation of loadout limits and force visibility is pending; verify manually if needed.

## Strike Squad v0.5 — equipment and psychic powers
- One Daemon Hammer OR Warding Staff per full five models, shared limit. Separately, one Heavy Psy-lance + Dagger per full five models, on a different Grey Knight. Justicar may choose Sword, Falchions, Halberd or exclusive Greatsword only.
- The Justicar is ordered first. The Psychic powers group includes mandatory Aegis of Titan and a choice of exactly one of the six additional powers at their existing costs.
- No inherent Deep Strike. Selecting Ætheric Translocation or Gate of Infinity grants Deep Strike to all models; standard reserve deployment is separate from the on-field psychic teleport. Other powers do not grant Deep Strike.
- Native unit-scoped per-five constraints replace the earlier custom errors. In-app behavior still needs verification.

## Interceptor Squad v0.2 — implemented in catalogue revision 6
- Troops: 210 points for one Justicar and four Interceptors; +40 points per extra Interceptor, maximum ten models. Stats identical to Strike Squad. Vanguard (1), Deep Strike and Ætheric Shunt are built in; no Line.
- Ætheric Shunt: Rapid WP -1, scatter D6+2"; Focused WP -3, scatter D3+1". Replaces movement; no charge afterwards. See full catalogue rule for timing, placement, failure, Intercept and army-wide limit.
- Justicar: Force Sword or Falchions free, Halberd +5, Daemon Hammer +15. Ordinary Interceptor: Sword or Falchions free, Halberd +5, Warding Staff +10 (1 per 5), Incinerator + Dagger +20 (2 per 5, replaces both weapons). No Greatsword or Heavy Psy-lance.
- Incinerator: Template / FP1 / RS6 / AP4 / D1; Template, Panic (1), Breaching (6+), Consecrated Flame; Flame trait.
- Choose exactly one power: Aegis of Titan (free, optional), Hammerhand (free), Astral Aim (+5), Sanctuary (+10), Quicksilver (+10, WP -2, +1 I in own Assault Phase), Psybolt Ammunition (+25). No separate teleportation power selection.

## Purgation Squad v0.1 — catalogue revision 7
- Support: 175 pts for Justicar and four Purgators; +30 pts per extra Purgator, maximum ten. Justicar WS5 BS5 A2; Purgator WS4 BS4 A1. No Line or Vanguard.
- Relentless Purification: count as Stationary for weapon-rule bonuses; does not override Tactical Status or compulsory Snap Shots.
- Sword or Warding Staff free; Justicar may take Navigator Staff +30 (WP -2, +1 BS to unit for Shooting Phase). Four special ranged weapons per full five models, shared limit: Incinerator +5, Psilencer +10, Psycannon +20. Retain melee weapon.
- Psycannon 36 inches: sustained FP3 RS7 AP4 D1, Breaching (4+), Shred (4+); focused FP1 RS10 AP2 D1, Armourbane, Ordnance (D), Overload (1).
- Mandatory Aegis of Titan; optional one additional power: Hammerhand +5, Sanctuary +15, Psybolt Ammunition +30, Ethereal Advance +20, Ætheric Translocation +5. See catalogue for full effects.
- New Recruit runtime validation of shared weapon limit and detachment availability remains pending.

## Sanctic Breacher Squad v0.1 — catalogue revision 8
- Troops: 235 pts for Justicar and four Breachers; +45 pts per additional Breacher, maximum ten. WS5 BS4 I3 A3 W2 SAV2+ INV6+ throughout. Line (1); Infantry, no Heavy Sub-Type, Run permitted.
- Bolt pistols only. Sword free, Halberd +5. Ordinary Breachers share two Daemon Hammers or Bulwark Greatswords per full five models (+15 each). Justicar may separately take either weapon +15 or a Warding Staff +10; no other model can take a staff. No Falchions.
- Bulwark Greatsword: IM I, AM A, SM +2, AP3, D1; Breaching (4+), Shred (4+), Duellist's Edge (1), Sanctic Bane.
- Mandatory Sanctic Bulwark (WP -2, 5++ until next own Player Turn). Up to one additional power: Aegis of Titan +5, Hammerhand free, Ætheric Translocation +10, Righteous Fury +15 (WP -3, +1 A), Unyielding Aegis +35 (WP -4, Eternal Warrior (1)), Psychic Deflection free (WP -1, enemy ranged RS -1). Full timing in catalogue.
- New Recruit runtime validation of shared equipment limits and detachment visibility remains pending.

## Brotherhood Terminator Squad v0.3 — catalogue revision 9
- Support (the game system has no separate Heavy Support category): 325 pts for Justicar and four Terminators; +60 pts per additional Terminator, maximum ten. M6 WS5 BS4 S4 T5 W2 I4 A3 LD9 CL9 WP8 IN7 SAV2+ INV4+; Justicar BS5 A4 WP9 IN8. Infantry, no Heavy Sub-Type, Rush permitted. Deep Strike, Vanguard (1), Indomitable Brotherhood.
- Sword, Halberd and Falchions free; Daemon Hammer +10 without quantity limit. Justicar may take Nemesis Greatsword +15. No Warding Staff except Apothecary.
- One ordinary Terminator per full five may replace Combi-bolter with Incinerator +5, Psilencer +10 or Heavy Psy-lance +20. Justicar may separately take any of those or Psycannon +20. Brotherhood Banner +30, Justicar only: Vanguard (2) while alive; only Combi-bolter or Psycannon allowed with banner.
- One Apothecary upgrade per squad +40: loses ranged weapon, gains Greatsword or free replacement Warding Staff, grants unit Feel No Pain (6+) while alive. No hammer for Apothecary.
- Innate Titan's Judgement (WP -2, +1 Wound Tests); up to one additional power: Ætheric Translocation free (WP -2), Adamantine Ward +10 (WP -3, incoming Strength -1), Righteous Ascendance +15 (WP -3, +1 A), Nemesis Ascendance +20 (WP -3, +1 melee Damage, including D3 hammers).
- New Recruit runtime validation of shared limits and detachment availability remains pending.

## Paladin Squad v0.4 — catalogue revision 10
- Elites: 300 pts for Paragon and two Paladins; +95 pts per additional model, maximum six; maximum two squads per roster. M6 WS6 BS5 S4 T5 W3 I4 A3 LD9 CL9 WP9 IN9 SAV2+ INV4+; Paragon I5 A4 LD10 CL10 WP10. No Heavy Sub-Type, Eternal Warrior, Line or Vanguard. Deep Strike built in.
- Nine Trials of Titan: enemy units within 8 inches suffer -1 to Characteristic Checks, non-stacking; immunity to hostile psychic powers, not ordinary Psychic weapon attacks. Allied and own powers allowed.
- Standard Force Sword and Combi-bolter. Greatsword, Halberd, Falchions +10 each; Paladin Daemon Hammer +25, two per full three models; Blade of the Paragon +15, Paragon only. All non-Apothecary models may replace Combi-bolter with Incinerator +5, Psilencer +10, Heavy Psy-lance +20 or Psycannon +20.
- Paragon may take Banner of the Nine Trials +40, +1 to Characteristic Checks while alive. One ordinary Paladin may become Apothecary +50, grants unit Feel No Pain (5+) while alive, loses all previous weapons and receives mandatory exclusive Warding Staff with Sanctic Discharge ranged profile. No other model may take staff.
- Distortion of Reality innate WP -5, once successfully per battle, INV3+ against ranged attacks until next own Player Turn. Up to one additional power: Unbreakable Will +20 WP -2 FNP5+; Nemesis Supremacy +30 WP -4 +1 S and A; Judgement of the Emperor +40 WP -3 Murderous (6+) and -2 A; Wrath of the Nine Trials +60 WP -5 +1 S, Critical Hit (6+), -2 A. Minimum one attack.
- Grey Knights Elites cannot receive Prime Status, except one Paladin Squad per entire roster. Paladin Prime Status selection is present; its custom advantage remains pending author specification. No unique benefit assigned yet.
- New Recruit runtime validation of roster limits, equipment limits, Prime category behavior and detachment availability remains pending.

## Lord Paragon v0.7 — catalogue revision 11
- High Command, 0–1 per roster, 225 pts. Infantry (Command): M6 WS7 BS5 S4 T5 W4 I5 A5 LD10 CL10 WP10 IN9 SAV2+ INV4+. Deep Strike, no innate Eternal Warrior, no Heavy Sub-Type, Line or Vanguard.
- Exalted Nine Trials: enemies within 10 inches suffer -1 to Characteristic Checks, non-stacking with Paladin aura. Immunity to hostile psychic powers, not ordinary Psychic weapon attacks. No innate re-rolls.
- Melee: Greatsword free (S+3 AP2 D2, Shred 4+, Duellist's Edge 2); Halberd +10 (IM+1 S+2 AP2 D1, Shred 4+, Duellist's Edge 1); Falchions +15 (AM+2 S+1 AP3 D1, Breaching 4+, Shred 4+); Daemon Hammer +25 (IM-3 S+5 AP2 D2, Impact (D), Armourbane). All have Sanctic Bane.
- Ranged: Combi-bolter free, Incinerator +5, Psilencer +10, Heavy Psy-lance +20, Psycannon +20, Exalted Psycannon +30 (standard profiles, sustained FP4). Innate Edict of Annihilation R18 FP4 RS6 AP3 D1, Breaching 4+, Shred 5+, Panic 1, Sanctic Bane, Psychic. Normal shooting without WP check or psychic action.
- One relic maximum: Aegis of the First Paladin +30 (passive Eternal Warrior 1, WP -6 activation upgrades to 2 until next own Player Turn), or Terminus +50 (replaces melee weapon, IM I AM A SM+3 AP2 D3, Duellist's Edge 2, Murderous 6+, Sanctic Bane; NO Shred).
- Up to one additional power: Judgement of the Nine +30 WP -3 Murderous 5+ without attack penalty; Martial Ascendancy +15 WP -2 +1 S; Dominion of Silence +20 WP -3 enemy within 8 inches -1 I. Effects last current Assault Phase. Shield activation separate. Bulwark of Conviction removed.
- Gambit Execution of the Unworthy: once per Challenge, -2 Focus Roll and +1 melee Damage for current Strike Step within Challenge only.
- In-app validation of loadouts and detachment availability remains pending; some weapon rules are represented as profile text rather than linked definitions.

## Lord Paragon v0.8 — catalogue revision 12
- Nemesis Paragon Greatsword: IM -1, AM A, SM +3, AP2, D2; Duellist's Edge (1), Sanctic Bane. No Shred. Free.
- Nemesis Paragon Halberd: IM +1, AM A, SM +2, AP2, D1; Duellist's Edge (1), Sanctic Bane. No Shred. +10 pts.
- Terminus: IM I, AM A, SM +3, AP2, D2; Shred (4+), Duellist's Edge (2), Murderous (6+), Sanctic Bane. +50 pts. Replaces prior v0.7 profile.
- All other Lord Paragon options, restrictions, rules and prices unchanged. Runtime New Recruit validation remains pending.

## Lord Paragon v0.9 — catalogue revision 13
- Base cost increased to 280 pts. All v0.8 weapon profiles and other prices remain unchanged.
- Exactly one loadout: no relic (normal melee and ranged choices); Aegis of the First Paladin +30 (normal melee choice, no Combi-bolter or special/heavy ranged weapon); Terminus +50 (additional melee weapon, retains normal melee choice and mandatory Combi-bolter, no special/heavy ranged weapon).
- Edict of Annihilation remains innate in all three loadouts. No simultaneous relics. Normal melee weapon selection rules apply; no custom extra attack for carrying two weapons.
- These restrictions supersede the earlier relic descriptions. Runtime New Recruit validation remains pending.

## Catalogue revision 14 — Purifiers and Paladin weapons
- Purifier Squad v0.4: Elites, 270 pts for Knight of the Flame and four Purifiers; +50 per additional model, maximum ten. Maximum three squads per roster; no Prime Status. Vanguard (1), Fearless, Purifying Brotherhood, Flame of Conviction. Combi-bolters only. No special/heavy ranged weapons.
- Purifier Blade: IM I AM A SM+1 AP3 D1; Breaching (4+), Shred (4+), Purifying Cascade (4), Sanctic Bane. Heavy Purifier Blade +20 for Knight of the Flame only: IM-1 AM A SM+3 AP2 D2, Purifying Cascade (5), Sanctic Bane. Cascade generates one non-recursive automatic hit at listed strength, AP-, D1 per enemy model destroyed by the weapon.
- Innate Cleansing Flame (WP-2, one RS5 AP4 D1 hit per surviving model, range 8 inches, Breaching 5+, Shred 5+, Sanctic Bane), Aegis of Purity (WP-3, SAV2+ and FNP5+ until next own Player Turn). Up to one additional power: Sanctified Blades +15 WP-2 +1 melee S; Purifying Nova +25 WP-3 D6 hits per enemy unit within 6 inches; Incandescent Wrath +25 WP-3 ranged Deflagrate; Soulfire of Titan +45 WP-4 enemy melee INV worsens one step, 6+ lost.
- Paladin Greatsword now IM-1, Duellist's Edge (1), Sanctic Bane, no Shred. Paladin Halberd loses Shred and retains Sanctic Bane. Paladin Daemon Hammer now IM-3. Other stats, prices and equipment restrictions unchanged. Terminus remains exclusive to Lord Paragon.
- Runtime verification in New Recruit remains pending; some rules (including Fearless and Duellist's Edge) are represented by text rather than linked core rules.
