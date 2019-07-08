This page contains a list of ideas and enhancements that have been proposed and discussed by players. 

# General game behaviour and game model

* Turns per day. As mentioned in [#197](https://github.com/nicupavel/openpanzer/issues/197), even though each scenario has a special parameter indicating how many turns should pass before a new calendar day starts, it is not accounted for. In other words, at the moment every turn triggers a new calendar day.

* Profiles/rule sets. Even though we try to follow game model as defined in PGII, there are ideas and proposal to experiment with slightly different rules. As an example, artillery support during the ranged attack, ranged anti-tank attack only during LOS, etc. Instead of hard-coding all these details in the game and arguing which model we should follow, we can just introduce support for "PGII default", "OpenGeneral default", and "custom" profiles so that we can experiment with different game behaviour.

# Unit model and related enhancements

* Disband/downgrade units. This enhancement has been asked by quite many people, and in fact, is part of the PGII functionality. And though unit downgrading might require more efforts, it should be relatively simple to add a new "disband" button so that we can sell the unit. To make it simple, the amount of received money can be calculated by the same formula which we use now while upgrading units.

* Transport options during upgrade (and related enhancements). As reported in #185, while upgrading a particular unit the game does not enforce you to upgrade the transportation unit, if so required. An idea expressed in #186 is even a more advanced solution that allows to attach/detach transport units.

* Basic and current unit strength. As reported in #193, at the moment the game only supports current unit strength, while SCN files define both basic and current unit strength. The use case is somewhat limited, but it might be useful to model core units of reduced size, e.g. just 2 companies instead of the whole battalion. Similarly, it would allow for buying units of reduced size, e.g. 5 instead of 10.

* Air-borne and air-transportable units. According to the PGII game model, there are units type, such as paratroopers, that can be deployed to any hex. And on the contrary to it, there are some units, such as light infantry and guns, that can be transported over air but can loaded/unloaded only at airfields. Our game follows somewhat simplified model, in which we do not account for those differences allowing any infantry unit to be transported over air and be paradropped at any hex. As the outcome, some scenarios are logically broken if played with OpenPanzer. There is "Green devils" campaign which is effectively not playable at all with the current version of the game.

* Flak and anti-air units. PGII has two different unit classes, Flak and anti-air, with somewhat different rules and behaviours for each of them; however, those differences are really questionable. For instance, OpenGeneral game deprecated Flak unit class completely and model all the units as anti-air with the corresponding unit attributes. I would suggest following the same principle. We can model all Flak units as anti-air class (and in fact some Flak units are already modeled as anti-air).

