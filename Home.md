# Welcome to the FTB Quests wiki!
### FTB Quests is a lightweight, team-based questing mod and is very simple to use.

### If you have a question, visit [FAQ](FAQ) first!

## Players

First, join or create a team by clicking `My Team` button in inventory, top-left corner. You can skip this step on singleplayer and most new modpacks, as you already are in a team by default.

After that, click on the Quests button, and a GUI will open:

![](https://i.imgur.com/RvrTW1i.png)

![](https://i.imgur.com/Zn4OlSZ.png)

You can change chapter by either clicking on the left side tab or pressing Tab key or 1-9 keys.

Click on a quest to see required tasks to complete it and rewards you can get for it. Some quests can require you to complete other quests before you can view it.

Click on task button to submit items from your inventory if the task consumes items, otherwise it will auto-detect them.

Click on reward button to claim a reward. If the reward name is blue, then it means only one person can claim the reward (It's called Team Reward because the whole team gets one reward (I know, the name is pretty unclear, I will figure out something better)), otherwise, everyone on team will get a copy (default).

Some tasks can't be completed from the GUI alone (e.g. FE / RF or IC2 energy tasks), so you may need to use a Task Screen block. More on task screens [here](Task-Screens).

## Developers

To become an editor, type `/ftbquests editing_mode` command (You don't have to have cheats enabled in singleplayer worlds for this command to work). New buttons will show up in the Quest GUI.

Click on + button on left to add a new chapter.

Right-click anywhere in chapter page to add a new quest.

Right-click on any chapter, quest, task or reward to open context menu from where you can edit objects, delete, move, etc.

To make quest A depend on quest B, [select](#shotcuts) quest and `Right-click` on quest A and click `Add selected quest as dependency`. To remove it, click `Remove selected quest from dependencies` instead.

Most objects have  Reset Progress and Complete Instantly available for testing purposes, it only affects your team.

### Shortcuts

- `Ctrl`+`Left mouse button` on quests to select them
- Hold `Shift` key to place quest off-grid
- Click with `Middle mouse button` on quest to move it
- Quests can be moved between chapters as long as you don't close the GUI
- `Ctrl`+`A` to select all quests in chapter
- `Ctrl`+`D` to deselect all quests in chapter
- `Ctrl`+`arrow key` to move selected quests by one slot