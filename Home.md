Scrapyard is a mod for Space Engineers. It places abandoned farms, yards, hangars and wrecks on planets, around players
who travel there. What it places comes from content mods, which anyone can write.

## Where to begin

- **You run a world, or play alone:** [Install and set up](Install-and-set-up) brings Scrapyard into your world and
  checks that it works. Then [Where clusters appear and how long they
  stay](Where-clusters-appear-and-how-long-they-stay) says what to expect, and [Commands](Commands) how to place
  one yourself.
- **You make content of your own:** you have your prefabs and write XML files that say how they stand together.
  Scrapyard needs no script from you. [Start a content mod](Start-a-content-mod) begins with a small farm, and [Try
  your content](Try-your-content) shows how to see it in the game. [Content elements](Content-elements) lists
  everything that a file can have.
- **Something looks wrong:** [Logs and messages](Logs-and-messages) explains what Scrapyard writes and what to do.

## Words

Some words come up again and again on these pages:

- **A cluster** is one place that Scrapyard has put on a planet, with all its buildings and vehicles.
- **A grid** is one building or vehicle of a cluster, with everything on it. What hangs on it by rotors, hinges, pistons
  or wheels are its **subgrids**.
- **Static** is a grid that is a station, as a building is. All others, such as vehicles, are **dynamic**.
- **A theme** and **a structure** are what a content mod describes: a theme is a whole cluster, a structure one building
  or vehicle with whatever stands around it.
- **The director** is the part of Scrapyard that places clusters by itself while players travel.
- **`Farm`** in the examples stands for the id of a theme you have, and `ScrapyardExample` for the id of its content
  mod.
- **A seed** is a number that decides everything a cluster draws by chance, except its loot.
- **The server** is the machine that runs the world: a dedicated server, or the game of the player who hosts it. In a
  world that you play alone it is your own game.
- **An admin** is a player whose rank in the game is Admin or Owner. If you play alone or host the world, you are the
  Owner. What starts with `/sy` is a command that an admin types into the game's chat.
- **A tick** is one step of the game. There are 60 in a second at full simulation speed. If the server is slower, a time
  in ticks takes longer.

Authors of content need some more:

- **A prefab** is the game's own file with one or more grids. You make it in the game. A structure is a prefab with the
  rules for how it stands on the ground.
- **A pool** is a list of structures from which one is drawn by chance.
- **A slot** is a place where something else goes, inside or beside a structure. The grid that has the slot is the
  **parent** of what comes there.
- **An anchor** is the grid in the middle of a theme, with the slots around it.
