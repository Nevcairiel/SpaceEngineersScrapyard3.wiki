## The settings file

Scrapyard keeps its settings for a world in the file `ScrapyardSettings.xml`. It writes the file when the world is
loaded for the first time. Every setting stands in it as an example inside a comment, with a description, its default
and the values it accepts. While it is a comment, the default counts. [All settings](All-settings) has the same list.

**Where it is.** For a world called `My World`:

```text
Dedicated server   <folder of the server's data>\Saves\My World\Storage\<number>.sbm_Scrapyard\ScrapyardSettings.xml
On your own PC     %AppData%\SpaceEngineers\Saves\<your Steam id>\My World\Storage\<number>.sbm_Scrapyard\ScrapyardSettings.xml
```

- The folder of the server's data is the one that has `SpaceEngineers-Dedicated.cfg` in it.
- `<number>` is the number of Scrapyard's Workshop item, the one at the end of the address of its Workshop page. For a
  local copy of the mod the folder is `ScrapyardCore_Scrapyard`.
- **`My World` is the name of the world as the game shows it,** with `-` in place of `:`. If the world itself is saved
  in a folder with another name, the settings are not in that one.

**To change it by hand:**

1. Stop the world. A change that is made while the world runs counts only at the next load, and until then it blocks
   changes in chat.
2. Take the example out of its comment and change the value. For example, `<Enabled>true</Enabled>` inside `<Signals>`
   turns the markers of the clusters on.
3. Save the file as UTF-8, with at most 64 KiB, and start the world.
4. Look for `Scrapyard: settings:` in the game's log. It says whether the file was read, and after `world overrides=`
   how many settings come from it. A setting that is written with its default counts too.

**What it accepts:**

- A switch is `true` or `false`, in lower case only.
- A whole number has digits only, without a sign.
- A decimal number may have a point, with digits on both sides, and an exponent such as `1e3`. It has no sign in front
  and no separators. A number so small that it would become 0 is refused.
- Spaces and line breaks around a value don't matter.
- A value is plain text. An attribute, a comment, another element or anything with `&…;` inside a setting makes that
  setting invalid.
- The names of groups and settings must be written exactly as in the file, with the same capitals. In chat the capitals
  don't matter.
- Keep `Version="1"` in the first element, and give it no other attribute.
- Don't write `<!DOCTYPE` anywhere, not even in a comment. The whole file would count as unreadable.

**What happens with a mistake.** A setting that can't be used falls back to its default, and the others stay valid. If a
setting or a group is there twice, neither copy counts. Two pairs fall back together: `Director.MinSpawnDistance` with
`Director.MaxSpawnDistance`, and `Signals.IntervalSeconds` with `Signals.VisibleSeconds`. The minimum can't be larger
than the maximum, and the markers can't show longer than the interval. If the file can't be read as a whole, all
settings have their defaults. Each of these mistakes also blocks all changes in chat. The log and `/sy errors` name
them. Stop the world, correct the file and load the world again. A warning about an unusual value blocks nothing. If
another program holds the file, it can't be read either, though nothing is wrong with it. Close that program and load
the world again.

**Back it up yourself.** "Save As" and the game's own backups leave the file out. After you restore a backup of a world,
the settings are still the ones from now.

**Take it to another world.** Copy the file unchanged into the folder of the other world while that world is stopped.
After a world has got another name, or after a change between a local copy of the mod and the Workshop, Scrapyard starts
with a new file. Copy the old one over in the same way. Two worlds with the same name share one file. Give them
different names if each should have its own settings.

**After an update of the mod** an old file still shows the old descriptions and the old defaults, and lacks new
settings. A setting that is a comment uses the new default all the same. If you change a setting in chat whose default
has changed since, a second block with the new text is added. The old one stays as a comment and does no harm. To see a
fresh file, copy yours, stop the world, remove the file and load the world. Then put your values back in chat, or stop
the world again and do it in the file.

## Change settings in chat

A setting has a full name of group and name, such as `Director.Enabled`. `/sy settings <key>` shows its value, what it
does and what it accepts. With a value behind the key it is saved, and `/sy settings reset <key>` takes it out of the
file again, so that the default counts. The file keeps all your other values and comments.

**When a change counts.** The reply says it. Most settings are saved at once and count from the next load of the world.
The reply then ends with the value that is still running, such as `saved for next world load (active 500)`. These are
different:

- `Director.Enabled`, `Signals.Enabled` and `Logging.Debug` count at once.
- The two ranges and the two durations under `Signals` count within about 2 seconds.

**A larger `Signals.DiscoveryRange` can't be undone.** Every cluster that has a player within the new range counts as
visited from then on, also while signals are off, and never shows its marker again. Raise it only if you want that. The
only way back is a backup of the world from before: stop the world, set the range back in the settings file, as a backup
doesn't have it, restore the backup and start.

**How to read a setting.** The value that is running stands first. The brackets say where it comes from:

| Shown | Meaning |
| --- | --- |
| `true (world)` | It is set in the file of this world. Also shown when it is the same as the default |
| `false (default)` | It is not set in the file |
| `60 ticks (default, invalid override)` | The file has a value that can't be used, so the default runs. Correct the file while the world is stopped |
| `60 ticks (default, pending 120 from world)` | 60 is running. 120 is saved and comes with the next load of the world |
| `60 ticks (default, pending source world)` | The value stays the same. Only the place it comes from changes with the next load |
| `false (temporary, saved true from world)` | The director was switched by a command until the next restart. Then the saved value counts again |
| `true (temporary, matches world)` | Switched by a command, and the same as what is saved |
| `true (saved false from world)`, as a warning | The switch was saved, but Scrapyard could not follow. Repeat the command |
| `unavailable this session (saved true …)` | This part of Scrapyard did not start. The saved value counts from the next load. The log says why it did not start |

**When a change is refused,** nothing is saved. The most frequent replies:

| Reply | What to do |
| --- | --- |
| `<key> conflicts with <other key> (<value>).` | The two belong together. Change the other one first |
| `Settings file changed. …` | Somebody changed the file while the world ran. Load the world again to use that file, or put the earlier file back and repeat the command |
| `Settings file missing. …` | Put the earlier file back and repeat the command. Without a copy, load the world again, which writes a new file with the defaults |
| `Fix settings XML while stopped and reload the world.` | The file has a mistake. `/sy errors` names it |
| `Keep one example for <key> while stopped and reload.` | The comment with the example of this setting stands twice in the file, word for word. Stop the world and delete one of the two |
| `Settings would exceed 64 KiB. …` | Stop the world and shorten the file, for example by comments you don't need |
| `Settings write failed. Original unchanged.` or `… Backup restored.` | Your settings are as before. Check the free space on the disk and the rights on the folder, then repeat the command |
| `Backup unverified. …` | The same, but `ScrapyardSettings.xml.bak` may now be incomplete. Don't use that file as a backup |
| `Settings writes blocked. …` | See [Repair the settings](#repair-the-settings) |

## Repair the settings

While a change in chat is saved, there are three files: `ScrapyardSettings.xml`, `ScrapyardSettings.xml.bak` with the
settings from before, and `ScrapyardSettings.xml.pending` with the new ones. `.pending` is removed when the new file is
checked. If it is still there, a save was interrupted, for example by a crash.

**In most cases you have nothing to do.** At the next load Scrapyard uses `ScrapyardSettings.xml` if it is complete, and
restores the settings from before if the file was clearly cut off in the middle of a save.

**If changes are still blocked:**

1. Stop the world.
2. Copy those of the three files that are there to another place.
3. Correct `ScrapyardSettings.xml`, or replace it by a file you know to be good. Look into `.bak` before you use it, as
   it can be incomplete too.
4. Remove `ScrapyardSettings.xml.pending`.
5. Start the world.

**To start with a fresh file,** remove `ScrapyardSettings.xml` and `ScrapyardSettings.xml.pending` while the world is
stopped. All settings are back at their defaults then.

**Lines in the log about this.** `settings: restored verified backup` means that the settings from before the change
were put back, so make the change again. `settings: cleared stale pending file` means that your settings file was fine
and only the leftover was removed.

If the server can't remove `ScrapyardSettings.xml.pending`, changes in chat stay blocked. Remove it by hand while the
world is stopped.

## Settings worth knowing

The settings file and [All settings](All-settings) describe each setting. For some it helps to know what they cost or
change.

- **`Director.MaxCandidatesPerJob` (96)** is how many places are looked at for a cluster. Raise it, for example to 200,
  if clusters often find [no place](Logs-and-messages#messages-about-the-search-for-a-place). The search then takes
  longer but is no heavier for the server. Until it ends no other cluster is started.
- **`Director.PlansPerJob` (4)** is how many good places are compared when some grids of a cluster find no room. Raise
  it to 8 if grids of long lines, such as the wagons of a train, are often missing. With 1 the first good place is
  taken, which saves some work and leaves more gaps.
- **`Spawn.StaticBurial` (0.5 m)** is how deep buildings are sunk at least under the lowest ground below them. A higher
  value hides more of a building, and the ground can then come up through its floor. Keep it well below 2.5 m, the
  height of one large block.
- **`Spawn.PieceTimeoutTicks` (600)** is how long a grid may take to appear. Raise it on a slow server if the log often
  says `gave up on the spawn of …`, or `it was not created in time`. The second one comes only [with debug
  on](Logs-and-messages#logs).
