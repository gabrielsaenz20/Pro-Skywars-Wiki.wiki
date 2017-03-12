<details>
<summary>**Config.yml**</summary>
  <p>

```yaml

MySQL:
  enabled: true
  ip: localhost
  port: 3306
  database: proskywarslatest
  username: test
  password: test
  offline-mode: true
MongoDB:
  enabled: false
  hostname: localhost
  port: 23603
  database: proskywars
  username: test
  password: test
General:
  enableTitles: true
  enable-vault: false
  use-money-for-kits: true
  use-money-for-cages: false
  use-money-for-trails: false
  use-money-for-perks: true
  disable-hunger: true
  refills: 1
  holograms-update-minutes: 1
  onJoinItems: true
  joinItemWorlds:
  - world
  disable-ingame-scoreboard: false
  disable-lobby-scoreboard: false
  disable-custom-nametags: false
  Use-Featherboard: true
  solo-skip-waiting-lobby: false
Leaderboards:
  enabled: true
  update-time-minutes: 10
LobbyScoreboard:
  enabled: true
  allowed-worlds:
  - world
  - swlobby
Broadcaster:
  enabled: true
  send-every: 60
MysteryBox:
  Material: ENDER_CHEST
  souls-price: 10
  use-coins: false
  coins-price: 50
  reward-command: pex add %player% %permission%
  broadcast: false
  reward-if-already-have: 50
  common-chance: 7
  rare-chance: 2
  legendary-chance: 1
  enable-kits: true
  enable-cages: true
  enable-trails: true
  enable-perks: true
GameTimes:
  lobbyTime: 20
  startingTime: 15
  timeUntilRefill: 60
  timefromRefilltoGameEnd: 180
  endTime: 10
Rewards:
  moneyOnWin: 50
  soulsOnWin: 2
  commandsOnWin: []
  moneyPerKill: 10
  soulsPerKill: 1
  commandsPerKill: []
Bungee-Mode:
  enabled: false
  hub: lobby
  shutdown-after-amount-games: 5
Saving-Task:
  enabled: true
  Save-Every-Minutes: 10
PlaceholderAPI:
  enabled: false
Whitelist Commands:
- sw leave
- help
Scoreboard-Animation:
  enabled: true
  delay: 4
  title:
  - '&e&lSKYWARS'
  - '&f&lSKYWARS'
  - '&6&lS&e&lKYWARS'
  - '&f&lS&6&lK&e&lYWARS'
  - '&f&lSK&6&lY&e&lWARS'
  - '&f&lSKY&6&lW&e&lARS'
  - '&f&lSKYW&6&lA&e&lRS'
  - '&f&lSKYWA&6&lR&e&lS'
  - '&f&lSKYWAR&6&lS'
  - '&e&lSKYWARS'
  - '&e&lSKYWARS'
  - '&e&lSKYWARS'
  - '&f&lSKYWARS'
  - '&f&lSKYWARS'
  - '&f&lSKYWARS'
  - '&e&lSKYWARS'
  - '&e&lSKYWARS'
  - '&e&lSKYWARS'
Holographic-Stats: swlobby=1105.6263962171179=7.0=474.83165109461567
Souls:
  defaultSouls: 100
  vip1Souls: 130
  vip2Souls: 160
GUI-Inventories:
  frame-material: IRON_INGOT
  Shop:
    kits: BOW
    cages: STAINED_GLASS
    trails: ARROW
    perks: ENCHANTMENT_TABLE
    stats: PAPER
    coins-souls: DOUBLE_PLANT
SignGlass:
  lobby-color-id: 5
  starting-color-id: 4
  ingame-color-id: 14
  end-color-id: 3
Redis:
  enabled: false
  hostname: localhost
  port: 15343
  password: ''
Arena-Items:
  kit-selector: BOW
  cage-selector: GLASS
  shop-selector: EMERALD
  leave-item: BED
LeaveCommands:
  enabled: true
  commands:
  - leave
CompassTracker:
  enabled: true
  cooldown: 5
Death-Commands:
  enabled: false
  Commands: []

 
```
</p>
</details>


<details>
<summary>**Messages.yml**</summary>
  <p>

```yaml
Prefix: '&7[&bSkyWars&7] '
Signs:
  title: '&9SkyWars'
  autojoin: '&6autoJoin'
  map-color: '&d'
  gamestate-color: '&a'
  no-solo-arenas: '&cThere isn''t any solo arena available!'
  no-team-arenas: '&cThere isn''t any team arena available!'
  solo: '&4&lSOLO'
  team: '&4&lTEAM'
CustomJoinSign:
- '&9SkyWars'
- '&a%gametype%'
- '&e&l%arena%'
- '&b%ingame%&7/&b%max%'
MysteryBox:
  title-1: '&bMysteryBox'
  title-2: '&e&lRight-click'
  no-enough-souls: '&c&lYou need at least 10 souls to use the Soul Well!'
  no-enough-money: '&c&lYou need at least 50 coins to use the Soul Well!'
  broadcast-kit: '&b%player% &7 has found kit &b%kit% &7 in the soul well!'
  broadcast-cage: '&b%player% &7 has found cage &b%cage% &7 in the soul well!'
  broadcast-trail: '&b%player% &7 has found trail &b%trail% &7 in the soul well!'
  broadcast-perk: '&b%player% &7 has found perk &b%perk% &7 in the soul well!'
  message-kit: '&7&lYou have found kit &b&l%kit% &7&lin the soul well!'
  message-cage: '&7&lYou have found cage &b&l%cage% &7&lin the soul well!'
  message-trail: '&7&lYou have found trail &b&l%trail% &7&lin the soul well!'
  message-perk: '&7&lYou have found perk &b&l%perk% &7&lin the soul well!'
  already-have: '&7Since you already have it you have received 50 coins.'
  Items:
    mystery-box-name: '&8SoulWell'
    glass-name: '&8Rolling...'
    confirm-menu-name: '&8Are you sure?'
    confirm-item-name: '&aConfirm'
    confirm-item-lore:
    - '&7Rolls for a random kit or'
    - '&7cage.'
    - ''
    - '&7Cost: &b10 Souls'
    deny-item-name: '&cDeny'
    deny-item-lore:
    - '&7Go back to previous'
    - '&7menu.'
Hologram:
- '&7&m---  &a %name%''s &7stats &m---'
- '&bKills → &e%kills%'
- '&bCoins → &e%coins%'
- '&bSouls → &e%souls%'
- '&bDeaths → &e%deaths%'
- '&bWins → &e%wins%'
- '&bProjectiles launched → &e%projectileslaunched%'
- '&bProjectiles hit → &e%projectileshit%'
- '&bBlocks placed → &e%blocksplaced%'
- '&bBlocks broken → &e%blocksbroken%'
- '&7&m----------------------'
In-Game-Broadcast:
  dead: '&e%player% &a has died!'
  dead-void: '&7%player% &efell into the void.'
  dead-suffocation: '&7%player% &esuffocated.'
  dead-drowning: '&7%player% &edrowned.'
  dead-lava: '&7%player% &eburnt to a crisp in lava.'
  dead-poison: '&7%player% &epoisoned.'
  dead-by-player: '&e%player% &awas killed by &e%killer%'
  dead-void-by-player: '&7%player% &ewas thrown into the void by &a%killer%'
  dead-burned-by-player: '&7%player% &ewas burned to death by &a%killer%'
  dead-projectile-by-player: '&7%player% &ewas shot to death by &a%killer%'
  dead-poison-by-player: '&7%player% &ewas poisoned by &a%killer%'
Arena-Messages:
  arrow-hit: '&7%player% &eis on &c%health% &eHP!'
Arena-Broadcast:
  player-join: '&a%player% has joined the game! &e%ingame%&7/&e%max%'
  player-leave: '&cPlayer &e%player% &cleave match! &e%ingame%&7/&e%max%'
  player-death: '&cYou are now a spectator!'
  player-disconnect: '&7%player% &elogged out!'
  player-left: '&cPlayer %player% left match! &e%ingame%&7/&e%max%'
  countdown: '&eGame will start in %time% seconds!'
  endBroadcast:
    top:
    - '&a&l---------------------------------------------'
    - '&f&l                      SkyWars                '
    - '                                                 '
    - '                  &eWinner &7- &b&l%winner%      '
    - '                                                 '
    first-killer: '                 &e&l1st Killer &7- %killer% - %kills%'
    second-killer: '                 &6&l2nd Killer &7- %killer% - %kills%'
    third-killer: '                 &c&l3rd Killer &7- %killer% - %kills%'
    bottom:
    - '                                                 '
    - '&a&l---------------------------------------------'
Scoreboard:
  in-game:
    title: '   &e&lSkyWars'
    footer: '&e-------------'
    tags:
      next-event: '&fNext Event: '
      players-left: '&fPlayers left: '
      kills: '&fKills: '
      map: '&fMap: '
      teams: '&fTeams: '
  lobby:
    title: '   &e&lSkyWars'
    footer: '&e-------------'
    tags:
      kills: '&fKills: '
      wins: '&fWins: '
      coins: '&fCoins: '
      souls: '&fSouls: '
      timer: '&fStarting in: '
LobbyScoreboard:
  title: '   &e&lSkyWars'
  footer: '&e-------------'
  tags:
    kills: '&fKills: '
    wins: '&fWins: '
    coins: '&fCoins: '
    souls: '&fSouls: '
    selected-kit: '&fUsing Kit: '
    selected-cage: '&fUsing Cage: '
    selected-trail: '&fUsing Trail: '
Titles:
  player-dead-1: '&cYou Died!'
  player-dead-2: '&7You are now a spectator'
  game-start-1: '&eGame Started!'
  game-start-2: '&bKill them all!'
  refill: '&eChests have been refilled!'
  winner-1: '&6Victory!'
  winner-2: '&7You were last man standing.'
  tie-1: '&cGame End'
  tie-2: '&7You weren''t victorious this time!'
  countdown-1: '&c%time%'
  countdown-2: '&ePrepare to fight!'
Items:
  return-to-lobby: '&c&lReturn to lobby &7(Right-click)'
  spectators:
    teleporter: '&a&lTeleporter &7(Right-click)'
    teleporter-menu: '&8Teleporter'
    spectators-settings: '&b&lSpectator Settings &7(Right-click)'
    spectators-settings-menu: '&8Spectator Settings'
    return-to-lobby: '&c&lReturn to lobby &7(Right-click)'
    no-speed: '&aNo Speed'
    speed-1: '&aSpeed I'
    speed-2: '&aSpeed II'
    speed-3: '&aSpeed III'
    speed-4: '&aSpeed IV'
  lobby:
    kit-selector: '&aKit Selector &7(Right-click)'
    kit-selector-menu: '&8Kit Selector'
    cage-selector: '&aCage Selector &7(Right-click)'
    cage-selector-menu: '&8Cage Selector'
  shop:
    shop: '&a&lShop &7(Right-click)'
    shop-menu: '&8Skywars Shop'
    go-back: '&aGo back'
    kits: '&aKits'
    kits-lore:
    - '&7Selection of unique kits.'
    - ''
    - '&eClick to view!'
    cages: '&aCustom Cages'
    cages-lore:
    - '&7Change the color of your'
    - '&7spawning cell.'
    - ''
    - '&eClick to view!'
    trails: '&aTrails'
    trails-lore:
    - '&7Change your projectile trail'
    - '&7particle effect.'
    - ''
    - '&eClick to view!'
    perks: '&aPerks'
    perks-lore:
    - '&7Selection of unique perks'
    - '&7for skywars.'
    - ''
    - '&eClick to view!'
    stats: '&aStats'
    stats-lore:
    - '&7Check your stats.'
    - ''
    - '&7Kills: &b%kills%'
    - '&7Deaths: &b%deaths%'
    - '&7Wins: &b%wins%'
    - '&7Projectiles Launched: &b%arrows_launched%'
    - '&7Projectiles Hit: &b%arrows_hit%'
    - '&7Blocks Breaked: &b%blocks_breaked%'
    - '&7Blocks Placed: &b%blocks_placed%'
    coins: '&aCoins and Souls'
    coins-lore:
    - ''
    - '&b%coins% &eCoins'
    - '&b%souls% &eSouls'
  kits-shop:
    shop-menu: '&8Kits Shop'
    lore-unlocked:
    - '&eArmor:'
    - '%armor%'
    - '&eItems:'
    - '%items%'
    - ''
    - '&aUnlocked'
    - ''
    - '&7Rarity: &b%rarity%'
    - '&eClick to select!'
    lore-locked:
    - '&eArmor:'
    - '%armor%'
    - '&eItems:'
    - '%items%'
    - ''
    - '&7Price: &b%price%'
    - ''
    - '&7Rarity: &b%rarity%'
    - '&eClick to buy!'
    lore-no-permission:
    - '&eArmor:'
    - '%armor%'
    - '&eItems:'
    - '%items%'
    - ''
    - '&7Rarity: &b%rarity%'
    - '&eCan be found in the soul well!'
  cages-shop:
    shop-menu: '&8Cages Shop'
    lore-unlocked:
    - '&7Select the %name% cage. This'
    - '&7change is cosmetic'
    - ''
    - '&aUnlocked'
    - ''
    - '&7Rarity: &b%rarity%'
    - '&eClick to select!'
    lore-locked:
    - '&7Select the %name% cage. This'
    - '&7change is cosmetic'
    - ''
    - '&7Price: &b%price%'
    - ''
    - '&7Rarity: &b%rarity%'
    - '&eClick to buy!'
    lore-no-permission:
    - '&7Select the %name% cage. This'
    - '&7change is cosmetic'
    - ''
    - '&7Rarity: &b%rarity%'
    - '&eCan be found in the soul well!'
  trails-shop:
    shop-menu: '&8Trails Shop'
    lore-unlocked:
    - '&7Select the %name% trail. This'
    - '&7change is cosmetic'
    - ''
    - '&aUnlocked'
    - ''
    - '&7Rarity: &b%rarity%'
    - '&eClick to select!'
    lore-locked:
    - '&7Select the %name% trail. This'
    - '&7change is cosmetic'
    - ''
    - '&7Price: &b%price%'
    - ''
    - '&7Rarity: &b%rarity%'
    - '&eClick to buy!'
    lore-no-permission:
    - '&7Select the %name% trail. This'
    - '&7change is cosmetic'
    - ''
    - '&7Rarity: &b%rarity%'
    - '&eCan be found in the soul well!'
  perks-shop:
    shop-menu: '&8Perks Shop'
Kit:
  kit-selected: '&aYou have selected kit &b%kit%'
  no-permission: '&cYou don''t have permission to use that kit!'
  kit-already-unlocked: '&cYou already have that kit!'
  kit-buy: '&aYou have bought kit &b%kit%'
  kit-no-enough-money: '&cYou don''t have enough money for that kit!'
Cage:
  cage-selected: '&aYou have selected cage &b%cage%'
  no-permission: '&cYou don''t have permission to use that cage!'
  cage-already-unlocked: '&cYou already have that cage!'
  cage-buy: '&aYou have bought cage &b%cage%'
  cage-no-enough-money: '&cYou don''t have enough money for that cage!'
Trail:
  trail-selected: '&aYou have selected trail &b%trail%'
  no-permission: '&cYou don''t have permission to use that trail!'
  trail-already-unlocked: '&cYou already have that trail!'
  trail-buy: '&aYou have bought trail &b%trail%'
  trail-no-enough-money: '&cYou don''t have enough money for that trail!'
Perk:
  already-unlocked: '&aSelected perk already unlocked!'
  perk-buy: '&aYou have bought perk &b%perk%'
  perk-no-enough-money: '&cYou don''t have enough money for that perk!'
  no-permission: '&cYou don''t have permission to use that perk!'
Teleport:
  line-1: '&a&lTeleporting you to the lobby in 3 seconds...'
  line-2: '&a&lRight-click again to cancel the teleport!'
  cancelled: '&c&lTeleport cancelled!'
ArenasGUI:
  menu-name: '&8Arenas'
  lore:
  - '                     '
  - '&ePlayers: &b%ingame%&7/&b%max%'
  - '&eType: &d%gametype%'
  - '&eState: &a%state%'
  - '                     '
  - '&bClick to join!'
PartyGUI:
  menu-name: '&8Party'
  item-name: '&aParty'
  material: MAGMA_CREAM
  lore:
  - '&eRight Click to open'
  - '&eparty menu.'
  invite-material: PAPER
  invite-name: '&eClick to invite a player to your party!'
  members-material: BLAZE_ROD
  members-name: '&eClick to show party members'
  leave-material: WOOL:14
  leave-name: '&cClick to leave party'
  not-in-party-material: WOOL:14
  not-in-party-name: '&aClick to create party!'
  party-members-menu-name: '&8Party Members'
  party-invite-menu-name: '&8Party Invite'
  slot: 8
  go-back: '&aGo back'
ArenaItem:
  material: WOOL:5
  name: '&aArena Selector'
  slot: 0
  lore:
  - '&eRight Click to select'
  - '&ean arena.'
ShopItem:
  material: EMERALD
  name: '&aShop'
  slot: 4
  lore:
  - '&eRight Click to open'
  - '&eskywars shop.'
Party:
  prefix: '&6[&a%partyname%&6]'
  created: '&6You have created the party &e%name%&6.'
  joined: '&6You have joined the party.'
  left: '&6You have left your party.'
  disband: '&6You were the leader of your party, disbanding party.'
  kicked: '&6You were kicked from the party by &e%kicker%&6.'
  kick: '&6You kicked &e%player% &7from the party.'
  invited: '&e%inviter% &6has invited you to join the party &e%party%&6.'
  invite: '&6You invited &e%player% &7to join your party.'
  player-joined: '&e%player% &7has joined the party.'
  player-left: '&e%player% &7has left the party.'
  player-disband: '&e%player% &7has disbanded the party.'
  player-kick: '&e%kicker% &7kicked &e%kicked% &7from the party.'
  player-invited: '&e%inviter% &7invited &e%invited% &7to join the party.'
  leader-quit: '&cParty leader left the game! Party disbanded. '
  party-declined: '&e%player% &7declined party invitation. '
  player-declined: '&cYou have declined invitation to &e%party% &cparty!'
  accept: '&7[&aAccept&7]  '
  accept-hover: '&aClick to join the party!'
  decline: '&7[&cDecline&7]'
  decline-hover: '&cClick to decline party invitation.'
Error:
  no-permission: '&cYou don''t have permission to do that!'
  teleport-cancel: '&c&lTeleport cancelled!'
  game-full: '&cThere is already enough players!'
  game-started: '&cThe game already started!'
  player-already-on-game: '&cYou are already on this game!'
  player-not-in-arena: '&cYou are not in an arena!'
  arena-not-exist: '&cThis arena does not exists!'
  party-already-exists: '&cThat party already exists.'
  party-not-exist: '&cThat party does not exist.'
  party-name: '&cYou did not specify a party name.'
  not-leader: '&cYou are not the leader of this party.'
  no-party: '&cYou do not have a party.'
  no-invite: '&cYou do not have an invite to join that party.'
  has-party: '&cYou already have a party.'
  player-in-party: '&cThat player is already in your party.'
  player-not-in-party: '&cThat player is not in your party.'
  player-has-invite: '&cThat player already has an invite.'
  player-has-party: '&cThat player already has a party.'
  player-no-party: '&cThat player does not have a party.'
  kick-self: '&cYou cannot kick yourself.'
  team-not-available: '&cThere isn''t any team available for a party on this arena.'
  party-size: '&cYou need a party of &b%teamsize% &cor less to be able to join this
    game!'
  not-party-leader: '&cYou are not party leader!'
  blockPlaceOutsideArena: '&cYou can''t place blocks outside the arena!'
GameState:
  Lobby: '&aLobby'
  Starting: '&eStarting'
  InGame: '&eInGame'
  End: '&bEnd'
Scoreboard-GameType:
  solo: '&e&lSOLO'
  team: '&e&lTEAM'
ArenasItem:
  material: WOOL:6
  name: '&aArena Selector'
  slot: 0
  lore:
  - '&eRight Click to select'
  - '&ean arena.'
CustomScoreboards:
  Events:
    Starting: Starting
    Refill: Refill
    ingame-to-end: GameEnd
    End: GameEnd
  lobby:
    title: '&eSkywars'
    scoreboard:
    - '%blank%'
    - '&fKills: &a%kills%'
    - '&fWins: &a%wins%'
    - '%blank%'
    - '&fCoins: &a%coins%'
    - '&FSouls: &a%souls%&7/%maxsouls%'
    - '%blank%'
    - '&fStarting In: &a%timer%'
    - '%blank%'
    - '&ewww.google.com'
  ingame-solo:
    title: '&eSkywars'
    scoreboard:
    - '&e&l%gametype% &7%date%'
    - '%blank%'
    - '&fNext Event:'
    - '&a%event% %timer%'
    - '%blank%'
    - '&fPlayers left: &a%ingame%'
    - '%blank%'
    - '&fKills: &a%killscounter%'
    - '%blank%'
    - '&fMap: &a%arena%'
    - '%blank%'
    - '&ewww.google.com'
  ingame-team:
    title: '&eSkywars'
    scoreboard:
    - '&e&l%gametype% &7%date%'
    - '%blank%'
    - '&fNext Event:'
    - '&a%event% %timer%'
    - '%blank%'
    - '&fPlayers left: &a%ingame%'
    - '%blank%'
    - '&fTeams: &a%teamscount%'
    - '%blank%'
    - '&fKills: &a%killscounter%'
    - '%blank%'
    - '&fMap: &a%arena%'
    - '%blank%'
    - '&ewww.google.com'
  main-lobby:
    title: '&eSkywars'
    scoreboard:
    - '%blank%'
    - '&fKills: &a%kills%'
    - '&fWins: &a%wins%'
    - '%blank%'
    - '&fCoins: &a%coins%'
    - '&FSouls: &a%souls%&7/%maxsouls%'
    - '%blank%'
    - '&fUsing Kit:'
    - '&a%kit%'
    - '&fUsing Cage:'
    - '&a%cage%'
    - '&fUsing Trail:'
    - '&a%trail%'
    - '%blank%'
    - '&ewww.google.com'
  not-in-arena: Not in arena!
Motd:
  Lobby: '&aLobby'
  Starting: '&eStarting'
  InGame: '&eInGame'
  GameEnd: '&bGameEnd'
CompassTracker:
  item-name: 'Tracking: &a%player% &fDistance: &b%distance%'
  message: '&aYou are now tracking player &b%player%'
  cooldown: '&eYou need to wait %seconds% seconds!'
Gui-Pagination:
  next-page: '&eNext Page'
  previous-page: '&ePrevious Page'
  next-page-material: STAINED_GLASS_PANE:5
  previous-page-material: STAINED_GLASS_PANE:14

```
</p>
</details>

<details>
<summary>**Kits.yml**</summary>
  <p>

```yaml
#-- Possible Items Structures --
# MATERIAL:ID:AMOUNT
# MATERIAL:ID:AMOUNT:ENCHANTMENT;level
# MATERIAL:ID:AMOUNT:ENCHANTMENT;level:CUSTOMNAME
# For Multiple enchantments use following structure: MATERIAL:ID:AMOUNT:ENCHANTMENT1;LEVEL,ENCHANTMENT2;LEVEL ...
# Example: 'LEATHER_CHESTPLATE:0:1:PROTECTION_FIRE;5,DAMAGE_ALL;1'
# For a list of enchantments, visit https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html
kits:
  Pyro:
    displayitem: FLINT_AND_STEEL
    permission: none
    rarity: Common
    price: 500
    lore:
      - '&7Set everyone on fire and'
      - '&7watch them burn while'
      - '&7you laugh and swim in lava'
    armoritems:
      - 'LEATHER_CHESTPLATE:PROTECTION_FIRE;5,DAMAGE_ALL;1' 
    items:
      - 'FLINT_AND_STEEL:0:1'
      - 'LAVA_BUCKET:0:2'
  Archer:
    displayitem: BOW
    permission: proskywars.archerkit
    rarity: Rare
    price: 500
    lore:
      - '&7Shoot your enemies and'
      - '&7kill them all!'
    armoritems:
      - 'LEATHER_CHESTPLATE:PROTECTION_FIRE;5,DAMAGE_ALL;1' 
    items:
      - 'BOW:0:1'
      - 'ARROW:0:10'
  ArmorSmith:
    displayitem: ANVIL
    permission: proskywars.armorsmithkit
    rarity: Common
    price: 500
    lore:
      -'&7Upgrade your items'
    armoritems:
      - 'DIAMOND_HELMET'
    items:
      - 'ANVIL:0:1'
      - 'ENCHANTED_BOOK:0:1:PROTECTION_ENVIRONMENTAL;3'
      - 'ENCHANTED_BOOK:0:1:DAMAGE_ALL;1'
      - 'EXP_BOTTLE:0:1'
  Armorer:
    displayitem: LEATHER_CHESTPLATE
    permission: proskywars.armorerkit
    rarity: COMMON
    price: 500
    lore:
      - '&7Receive a leather chest and leggings'
      - '&7that will help you stay alive'
      - '&7in the early stages'
    armoritems:
      - 'LEATHER_CHESTPLATE'
      - 'LEATHER_LEGGINGS'
    items:
      - 'BREAD:0:2'
  Miner:
    displayitem: STONE_PICKAXE
    permission: proskywars.minerkit
    rarity: COMMON
    price: 500
    lore:
      - '&7Your enchanted pickaxe will help'
      - '&7you mine faster than any one'
      - '&7giving you the advantage to get'
      - '&7decent gear and trap others'
    armoritems:
      - 'IRON_HELMET:PROTECTION_EXPLOSIONS;2'
    items:
      - 'STONE_PICKAXE:0:1:DIG_SPEED;1,DURABILITY;3'
      - 'COOKED_BEEF:0:2'
      - 'TNT:0:1'
      - 'REDSTONE_TORCH_ON:0:1'

```
</p>
</details>

<details>
<summary>**Cages.yml**</summary>
  <p>

```yaml
cages:
  Glass Cage:
    material: GLASS
    permission: none
    rarity: Common
    price: 0
  Blue Cage:
    material: STAINED_GLASS:3
    permission: proskywars.bluecage
    rarity: Rare
    price: 500
  BubbleGum Cage:
    material: STAINED_GLASS:6
    permission: proskywars.bubblegumcage
    rarity: Rare
    price: 600
  Yellow Cage:
    material: STAINED_GLASS:4
    permission: proskywars.yellowcage
    rarity: Common
    price: 250
  Dark Cage:
    material: STAINED_GLASS:15
    permission: proskywars.darkcage
    rarity: Rare
    price: 650
  Prison Cage:
    material: IRON_FENCE
    permission: proskywars.prisoncage
    rarity: Legendary
    price: 1000
  Pig Cage:
    material: MOB_SPAWNER
    permission: proskywars.pigcage
    rarity: Legendary
    price: 2500
  Redstone Cage:
    material: REDSTONE_BLOCK
    permission: proskywars.redstonecage
    rarity: Rare
    price: 400
  Notch Apple Cage:
    material: GOLD_BLOCK
    permission: proskywars.notchapplecage
    rarity: Rare
    price: 600

```
</p>
</details>


<details>
<summary>**Trails.yml**</summary>
  <p>

```yaml
#For trails you can only use Materials without color.
trails:
  Grass Trail:
    material: GRASS
    rarity: Common
    price: 500
    permission: none
  Sandstone Trail:
    material: SANDSTONE
    rarity: Common
    price: 500
    permission: proskywars.trail.sandstone
  Obsidian Trail:
    material: OBSIDIAN
    rarity: Legendary
    price: 2500
    permission: proskywars.trail.obsidian
  Melon Trail:
    material: MELON_BLOCK
    rarity: Rare
    price: 1000
    permission: proskywars.trail.obsidian
  RedStone Trail:
    material: REDSTONE
    rarity: Rare
    price: 1000
    permission: proskywars.trail.obsidian
  Brick Trail:
    material: BRICK
    rarity: Common
    price: 500
    permission: proskywars.trail.brick
  Emerald Trail:
    material: EMERALD_BLOCK
    rarity: Legendary
    price: 3000
    permission: proskywars.trail.emerald
  Pumpkin Trail:
    material: PUMPKIN
    rarity: Rare
    price: 2000
    permission: proskywars.trail.pumpkin

```
</p>
</details>

<details>
<summary>**Perks.yml**</summary>
  <p>

```yaml
perks:
  Arrow Recovery:
    enabled: true
    name: 'Arrow Recovery'
    material: ARROW
    price: 5000
    permission: proskywars.perks.arrowrecovery
    rarity: Rare
    lore-unlocked:
      - '&7Chance of getting back your'
      - '&7arrows on bow hit. (15%)'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&aUnlocked'
    lore-locked-permission:
      - '&7Chance of getting back your'
      - '&7arrows on bow hit. (15%)'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&eCan be found in the SoulWell!'
    lore-locked-money:
      - '&7Chance of getting back your'
      - '&7arrows on bow hit. (15%)'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&ePrice: &b%price%'
  Blazing Arrows:
    enabled: true
    name: 'Blazing Arrows'
    material: BLAZE_POWDER
    price: 7000
    permission: proskywars.perks.blazingarrows
    rarity: Rare
    lore-unlocked:
      - '&7Chance of shooting a fire'
      - '&7arrow with your bow. (5%)'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&aUnlocked'
    lore-locked-permission:
      - '&7Chance of shooting a fire'
      - '&7arrow with your bow. (5%)'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&eCan be found in the SoulWell!'
    lore-locked-money:
      - '&7Chance of shooting a fire'
      - '&7arrow with your bow. (5%)'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&ePrice: &b%price%'
  Bulldozer:
    enabled: true
    name: 'Bulldozer'
    material: ANVIL
    price: 10000
    permission: proskywars.perks.bulldozer
    rarity: Legendary
    lore-unlocked:
      - '&7Enemy kills give you'
      - '&7strenght 1 for 3 seconds.'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&aUnlocked'
    lore-locked-permission:
      - '&7Enemy kills give you'
      - '&7strenght 1 for 3 seconds.'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&eCan be found in the SoulWell!'
    lore-locked-money:
      - '&7Enemy kills give you'
      - '&7strenght 1 for 3 seconds.'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&ePrice: &b%price%'
  Instant Smelting:
    enabled: true
    name: 'Instant Smelting'
    material: FURNACE
    price: 3000
    permission: proskywars.perks.instantsmelting
    rarity: Common
    lore-unlocked:
      - '&7Automatically smelt mined'
      - '&7ores into ingots.'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&aUnlocked'
    lore-locked-permission:
      - '&7Automatically smelt mined'
      - '&7ores into ingots.'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&eCan be found in the SoulWell!'
    lore-locked-money:
      - '&7Automatically smelt mined'
      - '&7ores into ingots.'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&ePrice: &b%price%'
  Juggernaut:
    enabled: true
    name: 'Juggernaut'
    material: DIAMOND_HELMET
    price: 5000
    permission: proskywars.perks.juggernaut
    rarity: Rare
    lore-unlocked:
      - '&7Enemy kills give you'
      - '&7regen I for 4 seconds.'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&aUnlocked'
    lore-locked-permission:
      - '&7Enemy kills give you'
      - '&7regen I for 4 seconds.'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&eCan be found in the SoulWell!'
    lore-locked-money:
      - '&7Enemy kills give you'
      - '&7regen I for 4 seconds.'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&ePrice: &b%price%'
  Mining Expertise:
    enabled: true
    name: 'Mining Expertise'
    material: IRON_PICKAXE
    price: 3500
    permission: proskywars.perks.miningexpertise
    rarity: Common
    lore-unlocked:
      - '&710% chance to get 1 extra'
      - '&7ore per block mined.'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&aUnlocked'
    lore-locked-permission:
      - '&710% chance to get 1 extra'
      - '&7ore per block mined.'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&eCan be found in the SoulWell!'
    lore-locked-money:
      - '&710% chance to get 1 extra'
      - '&7ore per block mined.'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&ePrice: &b%price%'
  Resistance Boost:
    enabled: true
    name: 'Resistance Boost'
    material: IRON_CHESTPLATE
    price: 3500
    permission: proskywars.perks.resistanceboost
    rarity: Common
    lore-unlocked:
      - '&7Gain 10 seconds of resistance I'
      - '&7when the game starts.'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&aUnlocked'
    lore-locked-permission:
      - '&7Gain 10 seconds of resistance I'
      - '&7when the game starts.'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&eCan be found in the SoulWell!'
    lore-locked-money:
      - '&7Gain 10 seconds of resistance I'
      - '&7when the game starts.'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&ePrice: &b%price%'
  Speed Boost:
    enabled: true
    name: 'Speed Boost'
    material: DIAMOND_BOOTS
    price: 5000
    permission: proskywars.perks.speedboost
    rarity: Rare
    lore-unlocked:
      - '&7Get haste I for 10 seconds'
      - '&7when the game starts.'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&aUnlocked'
    lore-locked-permission:
      - '&7Get haste I for 10 seconds'
      - '&7when the game starts.'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&eCan be found in the SoulWell!'
    lore-locked-money:
      - '&7Get haste I for 10 seconds'
      - '&7when the game starts.'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&ePrice: &b%price%'
  Nourishment:
    enabled: true
    name: 'Nourishment'
    material: BREAD
    price: 3500
    permission: proskywars.perks.nourishment
    rarity: Common
    lore-unlocked:
      - '&7Every kill gives you full'
      - '&7hunger and saturation.'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&aUnlocked'
    lore-locked-permission:
      - '&7Every kill gives you full'
      - '&7hunger and saturation.'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&eCan be found in the SoulWell!'
    lore-locked-money:
      - '&7Every kill gives you full'
      - '&7hunger and saturation.'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&ePrice: &b%price%'
  Revenge:
    enabled: true
    name: 'Revenge'
    material: DIAMOND_SWORD
    price: 15000
    permission: proskywars.perks.revenge
    rarity: Legendary
    lore-unlocked:
      - '&75% chance to spawn a zombie'
      - '&7when you die.'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&aUnlocked'
    lore-locked-permission:
      - '&75% chance to spawn a zombie'
      - '&7when you die.'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&eCan be found in the SoulWell!'
    lore-locked-money:
      - '&75% chance to spawn a zombie'
      - '&7when you die.'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&ePrice: &b%price%'
  Fat:
    enabled: true
    name: 'Fat'
    material: GOLDEN_APPLE
    price: 7500
    permission: proskywars.perks.fat
    rarity: Rare
    lore-unlocked:
      - '&7Gains 4 seconds of absorption I'
      - '&7when the game starts.'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&aUnlocked'
    lore-locked-permission:
      - '&7Gains 4 seconds of absorption I'
      - '&7when the game starts.'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&eCan be found in the SoulWell!'
    lore-locked-money:
      - '&7Gains 4 seconds of absorption I'
      - '&7when the game starts.'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&ePrice: &b%price%' 
  Triple Shot:
    enabled: true
    name: 'Triple Shot'
    material: BOW
    price: 10000
    permission: proskywars.perks.tripleshot
    rarity: Legendary
    lore-unlocked:
      - '&75% chance of shooting 3 arrows'
      - '&7from a bow.'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&aUnlocked'
    lore-locked-permission:
      - '&75% chance of shooting 3 arrows'
      - '&7from a bow.'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&eCan be found in the SoulWell!'
    lore-locked-money:
      - '&75% chance of shooting 3 arrows'
      - '&7from a bow.'
      - ''
      - '&7Rarity: &e%rarity%'
      - ''
      - '&ePrice: &b%price%' 


```
</p>
</details>

<details>
<summary>**ChestTypes.yml**</summary>
  <p>

```yaml
#-- Possible Items Structures --
# MATERIAL:AMOUNT:CHANCE
# MATERIAL:AMOUNT:ENCHANTMENT:CHANCE
# MATERIAL:AMOUNT:ENCHANTMENT:CUSTOMNAME:CHANCE
# MATERIAL:AMOUNT:ENCHANTMENT;ENCHANTMENTLEVEL,ENCHANTMENT;ENCHANTMENTLEVEL:CHANCE
# Example: DIAMOND_SWORD:1:DAMAGE_ALL;2,DURABILITY;3:100
# MATERIAL:AMOUNT:ENCHANTMENT;ENCHANTMENTLEVEL,ENCHANTMENT;ENCHANTMENTLEVEL:CUSTOMNAME:CHANCE
# Example: DIAMOND_SWORD:1:DAMAGE_ALL;2,DURABILITY;3:&cUltraSword:100
# For material id use MATERIAL,ID: : :
# Example: WOOL,6:16:100
# For a list of enchantments, visit https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html
# For Mobs eggs use the following structure: MATERIAL:AMOUNT:null:Spawn (MOBNAME):CHANCE 
#Example: MONTER_EGG:1:null:Spawn Spider:50
types:
  default:
    Items:
      - 'GRASS:16:100'
      - 'DIAMOND_SWORD:1:DAMAGE_ALL:&cUltraSword:100'
      - 'WOOL,6:16:100'
  op:
    Items:
      - 'DIAMOND_SWORD:1:DAMAGE_ALL;2,DURABILITY;3:&cUltraSword:100'
      - 'DIAMOND_CHESTPLATE:1:100'
      - 'MONSTER_EGG:1:null:Spawn Zombie:40'
```
</p>
</details>