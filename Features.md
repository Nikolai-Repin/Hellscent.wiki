# Procedural Generation
The generation method uses a puzzle piece method to create unique dungeons from premade rooms. The algorithm first randomly rotates a spawn room to determine the direction the dungeon will fan out. Once done, the algorithm randomly chooses between hallways or rooms to add to the dungeon. It adds them until the input value the developers chose is fulfilled. Once met, it places a boss room that marks the end of the main path. Afterward, the dungeon randomly selects open hallways in an attempt to make a branch in the length that is specified in another value the developer can control. Once all the generation is complete, another algorithm closes any open hallways that the main algorithm didn’t use or couldn’t. Now, you have a usable dungeon has been generated that can be used with other algorithms to populate the dungeon.

# Weapons

# UI

# Enemies

