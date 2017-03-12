**Arena Setup Commands:**

-    **/arena wand** - Gives you wand tool to select corners of your arena.
-    **/arena create \<arenaname>** - Create new arena.
-    **/arena edit \<arenaname>** - Edit cuboid region for an arena.
-    **/arena remove \<arenaname>** - Remove an arena
-    **/arena setlobbyspawn \<arenaname>** - Sets arena lobby (pregame) spawn
-    **/arena setspectatorsspawn \<arenaname>** - Sets place where spectators will spawn on death.
-    **/arena setmainlobby \<arenaname>** - Sets the lobby where players will be teleported on game end/leave.
-    **/arena setminteams \<arenaname> \<value>** - Sets minimun required teams for game to start.
-    **/arena setmaxteams \<arenaname> \<value>** - Sets max number of players for an arena.
-    **/arena setteamsize \<arenaname> \<value>** - Sets the numberof players for each team.
-    **/arena addspawn \<arenaname>** - Adds spawn point for an arena.
-    **/arena addchest \<arenaname> \<defaultChestType> \<refillChestType>** - Adds chest you are looking to an arena and sets the default fill and the refill chest types (Use chesttypes.yml)
-    **/arena chestwand \<arenaname> \<defaultFillChestType> \<RefillChestType>** - Will give you a blazing rod that you can use to add chests to your arena.
-    **/arena removechest \<arenaname>** - Removes the chest you are looking from arena.
-    **/arena setevent \<eventName> \<arenaname>** - Sets Game end event for an arena.
-    **/arena removeevent \<arenaName>** - Removes all events from an arena.
-    **/arena join \<arenaname>** - Join an arena.
-    **/arena leave** - Leaves arena.
-    **/arena list** - Display a list of arenas.
-    **/arena forcestart** - Reduce the countdown time and force gamestart.

**Pro SkyWars Commands:**

-    **/sw join \<arenaname>** - Joins an arena.
-    **/sw join**- Opens arena selector for players with required permission.
-    **/sw autojoin** - Autojoin to best available arena.
-    **/sw shop** - Displays Skywars shop.
-    **/sw coins add/set/remove \<player> \<amount>** - Add. set or remove an amount of coins from player.
-    **/sw souls add/set/remove \<player> \<amount>** - Add, set or remove an amount of souls from player.
-    **/sw kits/trails/cages/perks add \<player> \<name**> - Unlock a kit, cage, trail or perk for a player.
-    **/sw addmysterybox** - Adds a new mystery box. (You need to be above the block and looking at it.)
-    **/sw hologram add/remove** - Set or remove stats holograms location.
-    **/sw removemysterybox** - Removes existing myster box. (You need to be above the block and looking at it.)
-    **/sw leave** - leave and arena.
-    **/sw reload** - Reloads plugin configuration.

**Party Commands:**

-    **/party create \<partyname>** - Creates a new party
-    **/party invite \<player>** - Send a invitation to your party
-    **/party join \<partyname>** - Join to a party (requires invitation)
-    **/party kick \<player>** - Kick a player from your party.
-    **/party list** - Check the players on your party.

**Kit Creation Commands:**

-    **/sw kit create \<kitname>** - Creates a new kit on kits.yml with current player inventory contents (armor and items) including enchantments.
-    **/sw kit setdisplayitem \<kitname> \<material>[:ID]** - Set the display item for a kit.
-    **/sw kit setpermission \<kitname> \<permission>** - Set the permission for kit usage.
-    **/sw kit setprice \<kitname> \<value>** - Set price for a kit (this feature will work only if you enable money use for kits on config.yml)
-    **/sw kit setrarity \<kitname> \<common/rare/legendary>** - Sets kit mysterybox rarity.
-    **/sw kit addloreline \<kitname> \<text>** - Set a new lore line for a kit.
-    **/sw kit lorereset \<kitname>** - Deletes lore for a kit.
-    **/sw kit save \<kitname>** - Reset inventory GUI's to show new kit.
