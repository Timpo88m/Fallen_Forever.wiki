# Needs System

This is the system that will drive NPC activity and consists of four major components:

* [Sustenance](https://github.com/Timpo88m/Fallen_Forever/wiki/Sustenance): Food and Drink
* [Sleep](https://github.com/Timpo88m/Fallen_Forever/wiki/Sleep)
* [Faction Needs](https://github.com/Timpo88m/Fallen_Forever/wiki/Faction-Needs)
* [Entertainment](https://github.com/Timpo88m/Fallen_Forever/wiki/Entertainment)

All needs will be weighted, and the highest weighted need will always be what the NPC pursues.

Sustenance will always be the highest driving factor. Hunger and Thirst will be the highest weighted.
Sleep will follow sustenance.
Following sleep, faction needs becomes a priority.
Finally, if all other needs are filled at least to a level below the misery/happiness stat's weight, entertainment is pursued to decrease misery (or increase happiness, if you want to think about it that way)

To put into perspective with weighting.

Sustenance stats are worth twice Sleep, which is worth twice Faction Needs, which is worth twice Entertainment.

Faction Needs is by far the most complex, as it will consist of several categories, and will be dictated most by the background simulations like the economy simulation, and the faction controller. 