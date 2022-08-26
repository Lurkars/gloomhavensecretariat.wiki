<h1>Gloomhaven Secretary Wiki</h1>

  <ul>
    <li><a href="#general">General Information</a></li>
    <li><a href="#basic">Basic Usage</a></li>
    <li><a href="#additional">Additional Setup</a></li>
  </ul>

  <h2 id="general">General Information</h2>

  <p>Gloomhaven Secretary is a Gloomhaven companion app and does bookkeeping of all entities values to gain more focus
    on gameplay. GHS is heavily based on the look&feel of the original Gloomhaven Helper (by Esoteric Software®). Since
    GHH is discontinued and not available anymore, GHS should become a well maintained successor, implementing all
    features of GHH, improvements and even more features. As GHS is a web application no installation is required and it
    runs in every modern browser even on mobile, still it can also be <a target="_blank"
      href="https://github.com/Lurkars/gloomhavensecretary#install">installed</a>. For usage with multiple clients
    sharing the same game, the server component <a target="_blank"
      href="https://github.com/Lurkars/ghs-server">Gloomhaven Secretary Server</a> is required.</p>
  <details>
    <summary>Current Features</summary>
    <ul>
      <li> Feature complete for base GH, JOTL, FC and CS (all needs testing, so please <a target="_blank"
          href="https://github.com/Lurkars/gloomhavensecretary#contributing">contribute</a>!)</li>
      <li>Tracking:
        <ul>
          <li>initiative sorting
          <li>health automatic exhausting/dead, max values for every level</li>
          <li>conditions automatic expire + automatic apply (wound, wound_x, regenerate, bane, poison, poison_x, ward,
            brittle)</li>
          <li>level, loot, experience of Characters</li>
          <li>Character Progress level, loot, experience, items, battlegoals, perks</li>
          <li>Character Attack Modifier Deck including perks (for GH, FC & JOTL)</li>
          <li>Elements automatic update state</li>
          <li>Monster Stats</li>
          <li>Monster Standees</li>
          <li>Monster Modifier Deck addition of Blesses and Curses, auto-shuffling</li>
          <li>Monster Ability Cards auto-shuffling, calculated values (separated for normal and elite)</li>
          <li>Character Summons </li>
          <li>Scenarios and Sections </li>
          <li>Party Sheet work in progress</li>
          <li>Markers (currently Hatchet only) </li>
        </ul>
      </li>
      <li>Eliminating the following physical components:
        <ul>
          <li>monster ability cards</li>
          <li>monster stats sheets</li>
          <li>monster attack modifier deck</li>
          <li>damage tokens</li>
          <li>condition tokens</li>
          <li>element board, element discs, round tracker, initiative tracker</li>
          <li>character HP/XP dials</li>
          <li>character boards</li>
          <li>character sheets</li>
          <li>party sheet</li>
        </ul>
      </li>
      <li>
        Other features:
        <ul>
          <li>i18n support</li>
          <li>PWA for installation on all devices!</li>
          <li>Synchronize state (+ settings) with GHS Server</li>
          <li>Permission management for different clients with GHS Server</li>
          <li>load custom JSON edition data for custom content!</li>
          <li>edit Monster Attack Modifier and Monster Ability decks (support for Diviner class mechanics): reveal
            cards, remove cards, re-order cards</li>
        </ul>
      </li>
    </ul>
  </details>

  <h2 id="basic">Basic Usage</h2>

  <p>On first start a new game is created. The current game is saved in the browser, so no game state is lost
    when closing the page and coming back later (please note: private/inkognito browsing modes of course deletes this
    data on closing!).</p>

  <p>Most setup is done via the <strong>Main Menu <img class="icon" width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/menu.svg"></strong> on the top left
    corner. A shortcut for current action is located next to the menu icon.</p>

  <h3 id="adding-character">Adding Characters</h3>

  <p>Open the <strong>Main Menu <img class="icon" width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/menu.svg"></strong> and click the <strong>Add
      Character</strong> button to choose characters.</p>

  <h3 id="set-scenario">Set Scenario</h3>

  <p>Open the <strong>Main Menu <img class="icon" width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/menu.svg"></strong> and click the <strong>Set
      Scenario</strong> button. Select the edition to get a list of all available scenarios for the selected edition.
    Click on the scenario number to setup the scenario.</p>

  <p>To play a custom scenario, select <strong>Custom</strong> option and optional enter a name for the scenario.
    Afterwards in the <strong>Main Menu <img class="icon" width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/menu.svg"></strong> click on the <strong>Add
      Monster</strong> button to add Monster.</p>

  <h3 id="scenario-level">Scenario level</h3>

  <p>On bottom in the middle the current scenario level with it's corresponding values for <strong>loot <img
        class="icon" width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/loot.svg"></strong>, <strong>trap damage <img class="icon"
        width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/trap.svg"></strong> , <strong>experience <img class="icon"
        width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/experience.svg"></strong> and <strong>hazardous terrain <img class="icon"
        width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/terrain.svg"></strong> are shown. The scenario level is automatically set based on the added character level.</p>

  <p>To adjust difficulty see <strong>Scenario level adjustment</strong> in <a href="#settings">Settings</a>.</p>

<p>To change the level manually just click on the values and first disable <strong>Automatic level calculation</strong>, afterwards select the corresponding level.<br>
The recommended level based on the character's level is highlighted with a lighter
    circle if not matching the current level. (To change character levels, see <a href="#updating-character">Updating
      character</a> or additional <a href="#managing-character">Managing character</a>.) For solo level calculation
    select the <strong>Solo</strong> option.</p>

  <h3 id="spawn-monster">Spawn Monster</h3>

  <p>To spawn monster, click on the <img class="icon" width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/plus.svg"> on the monster stat cards. For normal
    monster, click on the left <img class="icon filter-gray" width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/plus.svg"> icon, for elite on the right <img
      class="icon filter-yellow" width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/plus.svg"> icon and for bosses on the left <img class="icon filter-red"
      width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/plus.svg"> icon.</p>

  <h3 id="choose-initiative">Choose Initiative</h3>

  <p>Before starting the round, each character must have it's initiative set. The initiative can be set by clicking on
    the <strong>character portrait</strong>, the
    <img class="icon" width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/initiative.svg"> icon next to it or by entering it directly in the <strong>input
      field</strong> under the <img class="icon" width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/initiative.svg"> icon.
  </p>

  <h3 id="start-round">Start Round</h3>

  <p>After choosing initiative the round can be started by clicking the <strong>Draw</strong> button on the bottom left
    side. On start the monster ability cards are drawn and all figures are sorted by it's initiative. Now it's the turn
    of the first figure. The active figure is marked with a <span class="active-border">blue highlight</span> around
    it's portrait.</p>

  <h3 id="entity-menus">Entity Menus</h3>

  <p>On most turns values like hit points and conditions are updated. To do so, every entity has a <strong>menu</strong>
    for changing it's values.</p>

  <h4 id="updating-monster-entity">Updating monster entity</h4>

  <p>Every monster entity is represented by it's <strong>standee</strong> below the monster's ability card. Just click
    on the <strong>standee</strong> to open the menu for the monster entity.</p>

  <p>Change the hit points with the by clicking the <img class="icon" width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/minus.svg"> icon or <img
      class="icon" width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/plus.svg"> icon next to the <strong>big</strong> <img class="icon"
      width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/status/health.svg"> icon on the top left of the menu.</p>

  <p>Apply conditions by just clicking on the corresponding <strong>condition icon</strong>.</p>

  <p><strong>Curses</strong> and <strong>Blesses</strong> are automatically shuffled into or removed from the
    <strong>Monster Attack Modifier Deck</strong> by clicking the <img class="icon" width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/minus.svg"> icon or
    <img class="icon" width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/plus.svg"> icon next to the <img class="icon" width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/status/curse.svg"> or <img
      class="icon" width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/status/bless.svg"> icon.
  </p>

  <p>An entity is automatically dead when it hit points are below 1. To directly kill a monster entity click on the <img
      class="icon" width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/status/dead.svg"> icon.</p>

  <p>Additionally the maximum hit points can changed by clicking the <img class="icon" width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/minus.svg"> icon or
    <img class="icon" width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/plus.svg"> icon next to the <strong>small</strong> <img class="icon"
      width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/status/health.svg"> icon on the bottom of the menu. There is also a summon <img class="icon"
      width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/summons/blue.png"> icon to mark an entity as summoned.
  </p>

  <h4 id="updating-character">Updating character</h4>

  <p>To open the menu for a character click on the middle area of the character.</p>

  <p>Change the hit points with the by clicking the <img class="icon" width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/minus.svg"> icon or <img
      class="icon" width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/plus.svg"> icon next to the <strong>big</strong> <img class="icon"
      width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/status/health.svg"> icon on the top left of the menu.</p>

  <p>Apply conditions by just clicking on the corresponding <strong>condition icon</strong>.</p>

  <p><strong>experience</strong> and <strong>Loot</strong> gained during the scenario can be set by clicking the <img
      class="icon" width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/minus.svg"> icon or
    <img class="icon" width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/plus.svg"> icon next to the <img class="icon" width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/experience.svg"> and
    <img class="icon" width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/loot.svg"> icon.
  </p>

  <p>A character is automatically exhausted when it hit points are below 1. To directly mark a character as exhausted
    click on the <img class="icon" width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/status/exhausted.svg"> icon.</p>

  <p>Additionally the level can changed by clicking the <img class="icon" width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/level.svg"> icon. Change the
    level by selecting the corresponding number. The new maximum hit points are calculated automatically. The maximum
    hit points can also be changed manually by clicking the <img class="icon" width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/minus.svg"> icon or <img
      class="icon" width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/plus.svg"> icon next to the <img class="icon" width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/status/health.svg"> icon in the
    level menu.
  </p>

  <h4 id="adding-character-summons">Adding character summons</h4>

  <p>To add summons click on the <strong>big</strong> <img class="icon filter-gray" width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/plus.svg"> icon on the
    right side of the character. The summon indicator can be set by selecting a color and a number. Available summons
    are listed be below and are added by clicking on the summon indicator icon on the left to the name. Additionally
    custom summons can be added by entering a name in the text input field and clicking the summon indicator next to it.
  </p>

  <h3 id="end-begin-turn">End/Begin figure's turn</h3>

  <p>To end a figures turn click on the figure portrait. The next figure is automatically activated. Alternatively an
    inactive figure's turn can be started by directly clicking on it's portrait.</p>

  <h3 id="draw-attack-modifier">Draw attack modifier</h3>

  <p>The monster's attack modifier deck in on the bottom right on the screen. Click on the undrawn card to draw the next card. The last two drawn cards are next to each other. To view or edit the deck, click on one of the drawn cards.</p>

  <p>The character's attack modifier deck can be opened by clicking on the small attack modifier <img class="icon" width="20" src="https://github.com/Lurkars/gloomhavensecretary/raw/main/src/assets/images/attackmodifier/icon.png"> icon in the middle off the character. The deck openes and handles same as the monster's one. Additional all drawn rolling modifiers will be shown next to each other.<br>To close the deck just click somewhere on the character.</p>

  <h3 id="end-round">End round</h3>

  <p>When all figures made their turns just click the <strong>Next Round</strong> button on the bottom left to start
    preparing the next round.</p>

  <h3 id="add-section">Add Section</h3>

  <p>To add a section to the current scenario just open the <strong>Main Menu <img class="icon"
        width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/menu.svg"></strong> and click the <strong>Add
      Section</strong> button. Select the section same like in <a href="#set-scenario">Set Scenario</a>.</p>

  <h2 id="additional">Additional Setup</h2>

  <h3 id="settings">Settings</h3>

  <p>To open the <strong>Settings Menu</strong> open the <strong>Main Menu <img class="icon"
        width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/menu.svg"></strong> and click the <strong>Settings</strong> button. The following settings are
    available:</p>

<ul>
  <li><strong>Show calculated stats</strong> Ability values are calculated with stats, so instead of Attack +1 Attack
    4 is shown for an Attack value of 3 in the stats [default: true]</li>
  <li><strong>Add stats values to abilities</strong> Default stats values are added to the ability value, for example
    a Range value is automatically added to the Attack ability [default: true]</li>
  <li><strong>Elite standees first</strong> Show elite standees first when ordering standees [default: true]</li>
  <li><strong>Hide stats</strong> Hide stats of not spawned monster [default: true]</li>
  <li><strong>Drag Initiative/HP/XP/Loot</strong> Drag support for changing values. To change initiative drag over the character image. For hit points, experience and loot drag over the values  [default: true]</li>
  <li><strong>Show ability numbers</strong> Show the card number on ability cards [default: true]</li>
  <li><strong>Automatic scenario level</strong> Automatic set scenario level [default: true]</li>
  <li><strong>Scenario level adjustment</strong> Adjustment of the scenario level to change difficulty [default: 0]
  </li>
  <li><strong>Level bonuses adjustment</strong> Adjustment of the level used for bonuses calculation [default: 0]
  </li>
  <li><strong>&ge; 5 player rule</strong> (Only visible by &ge; 5 characters) apply Isaac's 5 player rules: Level+2,
    Bonuses-2 [default: true]
  </li>
  <li><strong>Automatic expire conditions</strong> corresponding conditions will automatically removed after the
    figures turn, for example <strong>Strenghen</strong> will be removed after turn [default: true]</li>
  <li><strong>Automatic apply conditions</strong> corresponding conditions are automatically applied before and after
    turn, for example when entity has <strong>Wound</strong> it will loose 1 HP on start of it's round [default: true]
  </li>
  <li><strong>Confirm applicable condidtion</strong> (only when <strong>Automatic apply conditions</strong> is set) certain
    conditions need confirmation to be applied, for example when decreasing HP with <strong>Poison</strong> confirm to
    loose 1 extra HP [default: true]
  </li>
  <li><strong>Automatic update element state</strong> the element state is automatically changed before each round
    [default: true]</li>
  <li><strong>Initiative required</strong> if unchecked, the order of the entities must be set manually with drag&drop
    [default: true]</li>
  <li><strong>Autoscroll</strong> automatic scroll to next active figure [default: true]</li>
  <li><strong>Active standees</strong> on monsters turn, every standee has an active state, double click on standee to
    mark as done [default: true]</li>
  <li><strong>Random standees</strong> add standees with an unused random number [default: false]</li>
  <li><strong>Disable standees</strong> Do not display standees (when <strong>Hide stats</strong> is set, add normal and elite monster separate) [default: false]</li>
  <li><strong>Zoom Out</strong> </li>
  <li><strong>Zoom In</strong> </li>
  <li><strong>Reset Zoom</strong> Resets the zoom level to the initial value</li>
  <li><strong>Show hints</strong> Show shortscuts and hints next to the main menu [default: true]</li>
  <li><strong>Fullscreen</strong> [default: false]</li>
  <li><strong>Disable column layout</strong> Completely disable two-column layout regardless of zoom and space
    [default: false]</li>
  <li><strong>Max. number of undos</strong> [default: 50]</li>
  <li><strong>Language</strong> [default: English]</li>
</ul>

  <h3 id="server">Server Connection</h3>

  <p>To synchronize a game state between multiple clients a separate server component is required to run a server. A
    public instance is
    available under <code>ghs.champonthis.de/server</code> port <code>443</code> with <code>secure</code> option.</p>

  <p>To connect to a running server, open the <strong>Main Menu <img class="icon" width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/menu.svg"></strong> and
    click on the <strong>Connect to Server</strong> button. In the server menu you need to setup the following fields:
  </p>

  <ul>
    <li><strong>Url</strong> the url (or IP) of the server [<code>ghs.champonthis.de/server</code>]</li>
    <li><strong>Port</strong> [<code>443</code>]</li>
    <li><strong>Password</strong> The password is your unique identifier for the game, you can also generate a random
      UUID for it.</li>
  </ul>

  <h3 id="custom">Custom Data</h3>

  <p>To add custom data or change existing data, make your data available over network. For example via GitHub pages on the internet. Afterwards just open the <strong>Main Menu <img class="icon"
        width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/menu.svg"></strong> and click the <strong>Data Management</strong> button. Under <strong>Edition Data Url</strong> add the URL to the data and click the <img class="icon filter-gray" width="20" src="https://github.com/Lurkars/gloomhavensecretary/blob/main/src/assets/images/plus.svg"> button.</p>

  <p>An example repository can be found at <a href="https://github.com/Lurkars/ghs-custom-demo" target="_blank">github.com/Lurkars/ghs-custom-demo</a> which is published at <a href="https://lurkars.github.io/ghs-custom-demo/" target="_blank">lurkars.github.io/ghs-custom-demo</a>. So as an example, add <code>https://lurkars.github.io/ghs-custom-demo/custom-demo.json</code> for a <i>complete</i> custom edition.</p>