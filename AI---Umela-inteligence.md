# Umela Inteligence - AI - Rychly uvod

Kazdy Monster ma svuj **Template** (sablonu).
Novy template muze byt vytvoren z xml souboru **MonsterData.xml**.
Kazdy template muze mit svou vlastni **umelou inteligenci**, sve vlastni nove skilly i staty (max HP, rychlost, stity, atd.).

**Nastaveni umele inteligence se venuje tato stranka.**

	<ai type="Ranged">
		<add id_module="1" priority="low" module="JumpMovement" param="interval" value="1"/>
		<set id_module="1" param="jumpAtEnemy" value="false"/>

		<set module="DamageSkill" param="onlyIfWithinRange" value="true"/>
	</ai>

# Nastaveni AI (chovani pri utoku na hrace)

Chovani se prizpusobuje pridavanim a upravovanim tzv. Modulů.

Kazdy modul definujou nejakou akci _(pr: strelba, uhybny manevr, atd.)_ - **zalezi na typu modulu**, ktery monster provede, pokud se dany modul zvoli. Volba noveho modulu probiha 5x za sekundu (**cyklus AI** probiha 5x za sekundu).

Pri volbe modulu jsou moduly **prochazene ve stejnem poradi, ve kterem byly pridany** _(tzn. prvni pridany ma "nejvyssi prioritu")_. **Pokud se nejaky modul vybere, tak se spusti a jiny modul uz v danem cyklu AI nemuze byt vybran**

To, jestli se dany modul pri prochazeni vybere, se urcuje behem kontroly parametru. [Seznam parametru modulu] je nize.

Pozn: AI je inteligentni a pokud nejaky modul trva dele, nez 0.2 sekundy (napriklad kouzleni skillu), tak novy modul nezacne dokud tento dany neskonci.

### Priklad
**Chci AI, ktera: pohybuje se "skakanim" nahodne (skace kazdou sekundu na vzdalenost 5), pokud doskaka blizko k hracovi, zacne do nej strilet s 25% sanci silny projektil jinak slaby projektily**

Postup:

1.  Nastavi se RunSpeed na 0 (aby se nemohl pohybovat jinak nez vyuzitim skillu pro skok)
2.  AI se pridaji skilly: Jump, Projectile, ProjectileStrong
3.  Pridaji se moduly s parametry:

- JumpMovement _(pouziva JumpSkill k pohybu smerem k hraci, skace trochu nahodne, neskace primo na hrace)_ : interval=2; minRange=5; jumpAtEnemy=false
- DamageSkill _(vystreli s 25% sanci silny projektil)_ : skill=ProjectileStrong, chance=25, onlyIfWithinRange=true
- DamageSkill _(s 100% sanci vystreli slaby projektil)_ : skill=Projectile, chance=100, onlyIfWithinRange=true

Prvni byl pridan JumpMovement, pak DamageSkill, pak dalsi DamageSkill ... JumpMovement se provede pouze pokud je vzdalenost vetsi nez 5, jinak se provede s 25% sanci druhy modul: DamageSkill, pokud ani ten se neprovede, tak se provede posledni modul, ktery vystreli slaby projektil na hrace.

Jak by vypadal XML kod:



	<ai>
		<add id_module="1" module="JumpMovement"/> <!-- Vytvoreni prvniho modulu (ma nejvyssi prioritu) (id=1) -->
		<add id_module="2" module="DamageSkill"/> <!-- Vytvoreni druheho modulu -->
		<add id_module="3" module="DamageSkill"/> <!-- Vytvoreni tretiho modulu -->

		<set id_module="1" param="interval" value="2"/> <!-- Nastaveni parametru prvniho modulu (id=1) -->
		<set id_module="1" param="minRange" value="5"/>
		<set id_module="1" param="jumpAtEnemy" value="false"/>

		<set id_module="2" param="skill" value="ProjectileStrong"/> <!-- Nastaveni parametru prvniho modulu (id=1) -->
		<set id_module="2" param="chance" value="25"/>
		<set id_module="2" param="onlyIfWithinRange" value="true"/>

		<set id_module="3" param="skill" value="Projectile"/> <!-- Sanci neni treba nastavovat, provede se automaticky pokud zadny jiny modul se predtim nespustil -->
		<set id_module="3" param="onlyIfWithinRange" value="true"/>

	</ai>



## Seznam parametrů spolecnych pro vsechny modulu

- "interval" : **jak casto** se dany modul muze spustit v sekundach _[pr. nastaveno "2.5" - modul se muze provest kazdych 2.5 sekund]_
- "chance" : **sance** ze se modul muze spustit _[pr. nastaveno "75" - je 75% sance ze se provede, "100" - 100%tni,...]_
- "minHp" - aby se modul mohl spustit, musi byt **pocet HP (v procentech ku max HP) VETSI NEBO ROVNO teto hodnote** _[pr. "50" - modul se provede pouze pokud pocet HP hrace je vic nebo rovny 50%]_
- "maxHp" - ...
- "minDistance" - aby se modul mohl spustit, musi byt **vzdalenost mezi monstrem a hracem VETSI NEBO ROVNO teto hodnote** _[pr. nastaveno "10" - vzdalenost musi byt aspon 10)]_
- "maxDistance" - ...

- "keepActiveFor" - pokud se dany modul jednou spusti, pak po tuto dobu bude porad automaticky spousten (v sekundach) _[pr. nastaveno "5" - bude spousten porad v nasledujicich 5 sekundach]_
_priklad uziti: 10% sance ze se monstrum zblazni a zacne vsude okolo sebe strilet naboje po dobu 5 sekund_

- "keepActiveForInterval" - jak casto se dany modul bude spoustet (v sekundach) **pokud je modul aktivovan parametrem keepActiveFor** _[pr. nastaveno "1" - bude se spoustet 1x az sekundu.. po dobu 5 sekund  (kdyz keepActiveFor="5"]_

- "moduleReuse" - pokud se dany modul aktivuje, pak se po tuto dobu nebude moct znovu aktivovat
_priklad uziti: vystrelit velmi silny projektil pokud je monstrum daleko od hrace, ale jen jednou za 10 sekund_

- "activateAfterTime" - dany modul se muze aktivovat az kdyz behem boje s hracem uplyne tato doba (v sekundach) [pr. nastaveno "10" - modul se muze aktivovat az po 10 sekundach)
_priklad uziti: za 10 sekund po zacatku boje zacit strilet hodne silny projektily_

- "enabled" : defaultne true, timto parametrem lze zakazat spousteni daneho modulu

_Poznamka:
**Kazdy z techto parametru ma vychozi hodnotu -1, coz znamena, ze se parametr pri spousteni modulu vubec nekontroluje. Pokud se modulu nenastavi parametr, pak se modul provede vzdycky (protoze neexistuje parametr ktery by spousteni omezil).**

Pokud prvni modul nema zadne parametry, pak se spusti vzdycky a velmi pravdpodobne se na dalsi moduly vubec nedostane a bude se dokola poustet ten prvni._

Krome techto parametru, vetsina ostatnich modulu ma svoje vlastni parametry ktere chovani modulu dale specifikuji.

## Typy dostupnych modulu a jejich parametry

#### Autoattack
Spusti autoattack (nejcasteji jde o utok zblizka) pokud ho monster má.

#### DamageSkill

#### JumpSkill

#### JumpMovement

#### EvasiveMovement

#### EvadeModule

#### FloatModule

#### LongRangeDamage

#### SelfBuffSkill

#### TeleportSkill

#### SpawnMinion

#### SpawnSkill

#### RambleAround

#### CoverAlly

#### WeakAggro

#### TODO FindLeader

#### TODO TeleportAway

#### TODO RunRandomDirection

#### TODO JumpRandomDirection

#### TODO KeepDistanceModule

#### TODO TeleportAroundPlayer

- "distance"





## AI Typy
**Kazda AI ma take svuj zakladni typ, ktery dale upravuje jeji chovani:**

Pokud neni vyslovne zadan typ, pouzije se automaticky Blank.

- Blank - pokud nema dostupny modul, jde smerem k hraci
- Melee - pokud nema dostupny modul, jde smerem k hraci; predpriprany modul Autoattack
- Ranged - pokud nema dostupny modul, stoji na miste; predpripravene moduly Autoattack a DamageSkill
- Immobile - nemuze se hybat, predpripraveny modul Autoattack
- Support
- Summoner - predpripraveny modul SpawnMinion
- Idle - nic nedela

Specialni:
Bouncing - nema moduly, pouze zbesile lita do vsech stran

Zadani typu v XML (na typ Melee):

	<ai type="Melee">
		<!-- nastaveni modulů... -->
	</ai>


## Priklady monster v XML

	<monster name="Hop">
		<visibleName>Hopsan</visibleName>
		<template>CustomCell</template>
		<stats> 
			<MaxHp>50</MaxHp>
			<MaxHp_scale>10</MaxHp_scale>
			<IsAggressive>true</IsAggressive>
			<AggressionRange>15</AggressionRange>
			<RambleAround>true</RambleAround>
			<RambleAroundMaxDist>4</RambleAroundMaxDist>
			<AlertsAllies>true</AlertsAllies>

			<MaxSpeed>0</MaxSpeed>
		</stats>

		<ai type="Ranged">
			<add id_module="1" priority="low" module="JumpMovement" param="interval" value="1"/>
			<set id_module="1" param="jumpAtEnemy" value="false"/>

			<set module="DamageSkill" param="onlyIfWithinRange" value="true"/>
		</ai>

		<add_skills>
			<JumpShort>
				<reuse>0</reuse>
				<range>5</range>
			</JumpShort>

			<Projectile>
				<range>8</range>
			</Projectile>
		</add_skills>
	</monster>

Vice v souboru MonsterData.xml


TODO teleportuje se na hrace a bouchne