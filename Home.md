Welcome to the project-bot wiki!

## Quick Links

* architecture
* bot
* module
* arena
* sandbox
* user interface

## Introduction

project-bot is a concept where users can test their coding skills while competing against each other in bot battles. 

### Battle

A bot battle takes place in an arena, and opposes 2 or more teams. Each team has one or more bots. The battle starts with each team's bots spread out randomly near the spawning point, and ends when all bots in a team have been destroyed or all bots on the field have run out of energy.

### Bot

Bots are a base frame that can be equipped with a set of modules and has user-defined code deciding which module to run and when.

### Module

Each modules provides an SDK and has user-defined code deciding how to use the module's abilities. Example modules include weapons, shields, engines, radars, etc.

### Energy, Power

Energy is a critical resource in project-bot. Bots frames come with their own limited energy source that can be supplemented with energy modules and capacitors. Energy is a finite resource for a bot. When the bot runs out of energy, it won't do anything. Power is a measure of how fast the bot gets to consume its energy. Capacitor modules increase the power output and allow the bot to use more of its modules' abilities at once.

### Damage

When taking damage, most often from another bot's weapon, the damage will either apply to the bot frame's integrity or to one of its modules' integrity, affecting the module's abilities. Once a bot frame's integrity has been fully damaged, the bot is considered destroyed.

### Arena

The arena is the terrain in which the battle takes place. It has borders and obstacles, preventing or hindering bot movement, visibility, and weapon penetration.
