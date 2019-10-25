# Description
Climate Run contains three levels, the antarctica, beach and forest level. Each level comes with progressively increasing difficulty and represent their own issue with global warming. The Antarctica level follows our character through a melting landscape of ice. The Beach level follow our character through a polluted beach. Finally, the forest level follows our character through a burning forest.

## Aim
The primary aim of all levels is for the player to survive. This means avoiding the obstacles to allow you to continue running. However, both the beach and forest levels have additional goals. This includes picking up rubbish to reduce pollution for the beach level and collecting seeds and putting out fires in the forest level.

## Obstacles
At the centre of every level their are three lanes of obstacles. These obstacles can be divided into segments which can be divided into pieces. Pieces include things such as a slide, a jump, a ramp, etc, as the segment is spawned visually appealing assets are placed on these pieces and the piece is not shown. A segment is a combination of these pieces, which spans all three lanes and takes up a fixed length (Collectable items are placed on these segments). After this length another segment is spawned.  

![](https://i.imgur.com/ewDisyt.png)  
_Example of a Ramp Piece_  

![](https://i.imgur.com/XGcEwDf.png)  
_Example of a visual of a Ramp Piece_  

These segments are randomly spawned from a list of prebuild prefabs. This gives a random flow of segments and therefore obstacles. The use of segments like this makes it easy to avoid any groups of obstacles which make the game unwinnable. It also helps make the difficulty of the level far more controllable by allowing us to simply manipulate the segments. Furthermore this breaks the monotony of the game and forces the user to stay on their toes to aniticipate their next move.

![](https://i.imgur.com/5h0I4U6.png)  
_Example of a segment_  

Because it functions as the tutorial, for the antarctica level the spawning of segments is slightly different. The segments are placed directly onto the world rather than spawned on top of it. This allows them to be at the right locations for the tutorial prompts. However, certain aspects of these obstacles are still random. And, for endless, the part of the world which is spawned is random, making the obstacles that spawn on that part of the world random.

## Surrounding World
Each level contains a world surrounding it's lanes and obstacles. For the antarctica level there are large mountains and water. For the beach level there are huts, sand and the ocean. For the forest level there is a burning forest. These worlds provide the level with a more involved feeling and improve the immersion of the game. Additionally these worlds also have an affect on the game which reflects the effects of climate change and other environmental impacts. For the antarctica level the ice falls from the side causing an avalanche obstacle. For the Beach level the surrounding area is polluted with trash which the player can remove by reducing the pollution, furthermore the garbage collectables are thrown by locals from the surrounding world. Finally, in the forest level, by jumping on a firetruck the player can put out nearby fires and grow new brushes.

## Endless
Endless levels function very similarly to their story counterparts. The main difference between the two is that for endless levels there are no cutscenes, this means the level only ends when the player loses. For antarctica, in addition to removing cutscenes it also randomises the spawning of the tiles the world is made up on. This in turn randomises the obstacles the player will encounter.