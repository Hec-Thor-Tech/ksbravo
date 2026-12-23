---
title: SBHBase Guide for s&box - KSBravo
description: How to play with SBHBase in s&box. Spawn nextbots, possess them, use the menus and learn every key.
---

# SBHBase Guide

SBHBase is our nextbot base for s&box. In the game you can spawn nextbots, control them yourself, change how they behave and make them fight each other. This page explains how it works.

## Get the game

The game is called **SBH Sandbox** and it is on the Steam Workshop for s&box. Subscribe to it on Steam and open s&box. Click **Library**, at the bottom left, and choose **SBH Sandbox**. You need s&box installed.

<a class="ks-btn" href="https://steamcommunity.com/sharedfiles/filedetails/?id=3861431297" target="_blank" rel="noopener">Subscribe on Steam</a>

![Library button at the bottom left of the s&box start screen](img/sbhbase-inicio.webp){ width="680" height="622" loading=lazy }

![SBH Sandbox in the s&box Library](img/sbhbase-library.webp){ width="680" height="465" loading=lazy }

<div class="ks-guia-rapida" markdown>
**Start here**

1. Hold <kbd>Q</kbd> and open the **SBHBase** tab.
2. Pick a category and click a nextbot. It appears where you are looking.
3. Look at it and press the **middle mouse button** to control it. Press <kbd>E</kbd> to let it go.
</div>

## Spawn a nextbot

<!-- FOTO 1: sbhbase-menu-q -->

Hold <kbd>Q</kbd> to open the spawn menu and go to the **SBHBase** tab. The categories are on the left: 2D nextbots, 3D memes, Toy Zombies, Sprunkis and more. Click a character and it appears where you are looking. Press <kbd>Z</kbd> to undo your last spawn.

The search box looks through every SBHBase character, not only the open category.

At the bottom of the tab there are two switches. Only admins can use them, and they apply to everyone in the game:

- **AI enabled**: turn it off and every NPC and nextbot stands still. Turn it on and they move again.
- **Ignore players**: nextbots do not see, hear or attack players. They still fight each other.

!!! tip "Want to look around in peace?"
    Turn on **Ignore players** before you spawn anything.

## Possess a nextbot

<!-- FOTO 2: sbhbase-posesion -->

Possessing a nextbot means you control it. There are three ways to do it:

- Look at the nextbot and press the **middle mouse button**. This is the fastest way.
- Hold <kbd>C</kbd>, right click the nextbot and choose **Possess**.
- Use the **SBH Possess** tool on the Tool Gun and left click the nextbot.

While you control it:

| Key | What it does |
| --- | --- |
| <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> | Move |
| Mouse | Move the camera |
| <kbd>Shift</kbd> (hold) | Run |
| <kbd>Space</kbd> | Jump |
| Left click | Attack |
| <kbd>E</kbd> or middle mouse button | Let it go |

A red outline shows who your attack will hit. Your own body stays where you left it and cannot be hurt until you come back. If the nextbot dies, the possession ends.

!!! note "When it does not work"
    - In multiplayer, only the host can possess nextbots for now.
    - With the Builder tool in your hand, the middle mouse button opens the Builder menu instead.
    - Dead nextbots cannot be possessed.

## The C menu

<!-- FOTO 3: sbhbase-menu-c -->

Hold <kbd>C</kbd> to free the mouse. Point at a nextbot to see its name and **health bar**. Right click it to see its options:

- **Possess**: take control of it.
- **Nextbot Settings**: open the settings of that character, such as speed, jump, damage and health. Changes are saved and apply to every nextbot of that character.
- **Back to Basic**: only on Sprunkis. It turns the Sprunki back into the basic one.

Below them you will find the normal s&box options, such as **Ignite** and **Delete**.

## Keys

| Key | What it does |
| --- | --- |
| <kbd>Q</kbd> (hold) | Open the spawn menu |
| <kbd>C</kbd> (hold) | Open the C menu |
| Middle mouse button | Possess the nextbot you are looking at |
| <kbd>O</kbd> | Turn the AI of all nextbots off or on (host or admins only) |
| <kbd>I</kbd> (tap) | Freeze or unfreeze the nextbot you are looking at. A frozen nextbot has a light blue outline |
| <kbd>I</kbd> (hold 3 seconds) | Unfreeze all of them |
| <kbd>G</kbd> | Put every nextbot on your screen in a squad |
| <kbd>B</kbd> (hold) | Zoom. Use the mouse wheel to zoom more or less |
| <kbd>N</kbd> | Take a clean screenshot, without the interface |

You can change these keys in the controls settings of the game, in the **SBHBase** group.

**How squads work:** look at some nextbots and press <kbd>G</kbd>: they become squad 1. Look at others and press <kbd>G</kbd> again: they become squad 2. There are four squads. Nextbots of the same squad are allies, and they attack everyone else. If there are no nextbots on your screen, <kbd>G</kbd> drops your weapon as usual.

## Special weapons

<!-- FOTO 4: sbhbase-armas -->

They are in the **SBHBase** tab, in the **Special Weapons** category. Click one and it goes straight to your hands.

- **2D/3D Converter**: shoot a 3D nextbot and it becomes its 2D version. Shoot it again to bring the 3D one back. It only works with characters that have both versions, and it keeps the health it had left.
- **Spartan Kick**: left click shouts first and kicks two seconds later. Right click kicks right away. If the kick hits, time slows down for a moment.

## Tool Gun tools

In the menu, open the **Tools** tab on the right and look for the **SBHB ToolGun** group:

- **SBH Possess**: control the nextbot you click.
- **SBH Stats**: change the health, damage and speed of one nextbot. Press <kbd>R</kbd> to restore it.
- **Group Spawner**: spawn many nextbots at once, in a square or a circle. Drag a character from the menu into its panel.
- **SBH Bodygroups**: change the skin and parts of a model.
- **SBH Bonemerge**: attach one model to another.
- **SBH Bones**: move, rotate and scale single bones.

## Settings

<!-- FOTO 5: sbhbase-ajustes -->

In the menu, open the **Settings** tab on the right and choose **SBHBase**. Only admins see this page.

- **AI (sandbox + SBHBase)** and **Ignore players**: the same two switches of the SBHBase tab.
- **Omniscient NPCs**: every nextbot knows where all its enemies are, even through walls.
- **Auto clean-up ragdolls**: dead bodies disappear after a while. Turn it off to keep them.
- **Fusion recipes**: lets some nextbots and props combine when you place them together with the Physics Gun.
- **High-res photos (Beta)**: the <kbd>N</kbd> key takes 4K screenshots. On some graphics cards the edges can look wrong.

## Editor bar

<!-- FOTO 6: sbhbase-barra-editores -->

When there is at least one nextbot on the map, a bar appears at the top of the menu. Use it to switch between the menus and the editors:

- **General Settings**: pick a character, change its values and edit the events of its animations.
- **Sprunkis** and **Beat**: they only appear when there is a Sprunki on the map. Use them to transform Sprunkis and to edit their faces to the rhythm.

## Need help?

Ask on our [Discord](https://discord.gg/bMudjAq2JR){target=_blank rel=noopener}, or watch the videos on [YouTube](https://www.youtube.com/@KSBravo){target=_blank rel=noopener}.
