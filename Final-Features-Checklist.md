#

#

# SE:306 Project 2 Final Checklist

## By Team 4 - Negative Zero Studios

Github: [https://github.com/PreetPatel/SOFTENG306A2/tree/master](https://github.com/PreetPatel/SOFTENG306A2/tree/PROTOTYPE)

**1. BASIC FEATURES TABLE**
(\*Y=Yes, N=No, P=Partial)

| **Features** | **Achieved?Y/N/P\*** | **Comments/Description** |
| --- | --- | --- |
| An engaging game world layout to go with the storyline (e.g. with scenes, objects, and actors)And/orOne completely playable level | Y | Three different levels that fit the storyline - a progression to different places in the world. Each level has a cutscene, which is used to give a story and information about climate change |
| A clear game objective | Y | The player must complete each level by collecting items and avoiding obstacles. |
| Central character (or avatar) design and functionality (or another related/corresponding feature if your design does not include a central character.) | Y | Flippy, a penguin. |
| Various other characters with different mechanics (e.g. actions, speech, movement.) | Y | Pingu the penguin, Chippy the Chicken, Darwin the gorilla- These characters are used to provide the player with context about the level that they appear in. Additionally, within the beach level there are characters which throw collectables onto the level. |
| A scoring system (e.g. points/time – either explicit to player or implicit; provide details of how its implemented if implicit, including examples in code.) | Y | Player gets points for how long they last in the level. Players can also pick up collectables to earn points. |
| A welcome screen (e.g. select a game, return to welcome screen and ability to start again.) | Y | The main menu is for the player to start the game, either in story mode or endless mode. The player can also change settings, such as disabling music and sound effects. |
| An exit screen (e.g. to congratulate player if finished all designed levels or to alert player to indicate game over.) | Y | When the player loses all their lives, a death menu will pop up. The player can retry, which will allow them to play again, or hit the &#39;Main Menu&#39; button.Once all three levels have been completed, the player sees an exit screen which thanks the player for playing and commends them for a job well done. |
| Some aspects of RNG (e.g. random item generation, enemy attacks except random level generation covered under &#39;design features&#39;) | Y | Random generation of obstacle layouts. |
| Playtesting of all above features within your own team. | Y | Actively tested during development |
| Playtesting of all above features BY at least one other team. List which team(s) playtested your game. | Y | Team 5 - SRS games |
| Playtesting of all above features FOR at least one other team. List which team(s) you (members from your team) playtested for. | Y | Team 5 - SRS games |

**2. DESIGN FEATURES TABLE**

| **Features** | **Achieved?Y/N/P\*** | **Comments/Description** |
| --- | --- | --- |
| A  player  life/health  system  where lives/health  can  be  lost/gained/maxed  out  (e.g.  3  lives max) | Y | Flippy has 3 lives which he loses when he runs into obstacles. When all lives are lost, it&#39;s game over. |
| A high score screen (and a mechanism for storing those high scores) allowing users to enter their name for the high score function | Y | In endless mode only, once the player dies, their score is taken and checked for a high score. If they have a high score, they will be asked to input a name. Once this is done, they will be able to check the high scores through the main menu. There are 3 different sets of high scores, one for each level. These high scores are saved in between sessions. |
| Monetisation -discuss in your report how your game/code design allows it to be modified to allow for multiple ways for the game to be monetised | Y | Discussed in Github Wiki. |
| Adding sound/music to the game and triggering on appropriate events | Y | Each level has its own music which reflects the content of the level. Sound effects occur for buttons, when the player loses a life, and death. The music and sound effects can be turned on and off in the Settings tab in the main menu. The player&#39;s choice is saved in between sessions |
| Implement a 2.5D or 3Dversion of the game | Y | The game is made in 3D. |
| Playtesting of all above features within your own team. | Y | Actively tested during development |
| Playtesting of all above features BY at least one other team. List which team(s) playtested your game. | Y | Team 2, Team 8 |
| Playtesting of all above features FOR at least one other team. List which team(s) you (members from your team) playtested for. | Y | Team 2, Team 8 |

**4. ADVANCED FEATURES TABLE**

| **Features** | **Achieved?Y/N/P\*** | **Comments/Description** |
| --- | --- | --- |
| Level Generation:Endless (exploration) mode | Y | On the main menu, the player can select Endless mode which will take them to a level selector. The player can select a level to play in Endless mode. In this mode, the levels have no cutscenes or tutorial text. The goal is to obtain the highest score possible, which the player can then save. As the level goes on, Flippy gets faster and faster which makes it more difficult to dodge obstacles. |
| Launching on app store(discuss and seek approval first.) | Y | The game can be launched on the app store, but we have not done so yet. Seeking approval |



**5. SERIOUS CONCEPT TABLE**
Please refer to &quot;Serious Concept Mapping Guide&quot; on Canvas for instructions on how to best fill this table.

| **Serious Concept Focus** | _Climate  Change awareness_ |
| --- | --- |
| **Self-Evaluation of Mapping Achieved** | Deep / Medium / Surface |
| **Aspects** | **Related Game Mechanics/Element(s)** | **Manifestation in Game Play (Examples, including screenshots as required.)** |
| Issue: Melting of Antarctic ice | The Antarctica level has been created to highlight the issues in Antarctica, and its melting ice. | The player is surprised by a sudden camera shake when playing the Antarctica level, indicating Antarctic ice breaking off or melting away. The player cannot do much to stop the ice melting, so all they can do is dodge the melting ice and avoid the holes created in them. At the end of the level there is a cutscene with the NPC called Pingu, who gave context at the start of the level. Pingu will give the player information about some causes of the melting ice in Antarctica. Furthermore, Pingu will give some suggestions on how the player can help stop, or at least lessen the pressing issues of the melting ice.  |
| Issue: Burning of Amazon Rainforest | The Forest level was created and designed to show the burning of forests around the globe, especially the amazon forests | The player dodges fallen trees and observes burning trees on the sides of the level. This is integrated into the game mechanics, and is shown inside the game world. The player will collect seeds along the level, which will increase their scores. This represents that the player is doing something good for the environment, as collecting seeds and planting them is a good way to recover from deforestation and burning. At the end of the level, we have added a cutscene with another NPC called Darwin, a Gorilla. He is similar to Pingu, and gives some context about the burning forests that he lives in. Again, Darwin will give the player some reasons why the forest is burning, and give some suggestions that the player can do to help. This includes things like, &#39;planting trees&#39;, or &#39;standing up for those who can&#39;t, and protecting their natural habitats&#39;.    |
| Issue: Plastic/Rubbish on beaches threatening ocean ecosystems | We have designed a Beach level devoted to rubbish and other pollutants and their effects on the ocean ecosystems. | The beach level is polluted with garbage and plastics, this is reflected in the piles of rubbish littered across the level. Additionally, the level contains a pollution bar which tells the player how polluted the beach is. As the pollution goes down the number of piles of rubbish spawned within the level is reduced. To reduce the pollution the player must pick up the collectible garbage items on the beach (these are thrown by local beach characters). This represents what players should do when they visit beaches. Picking up the garbage will also gain them points, which gives a positive note and sends a positive message to players. It tells them that picking up garbage in the beaches will help the environment and ecosystem around them. This level&#39;s goal is to show how human litter can cause changes to our environment. The cutscene for the beach level explains the damage that leaving garbage on beaches and in the oceans can cause to the local ecosystem. It has serious effects on the aquatic life, as it can physically harm animals, such as fish or penguins. It also causes ocean acidification, which is extremely harmful to the coral reefs.  |
| Issue: Running out of time to slow global warming | Choice of genre (Platform runner) | The player must act and think quickly in the game to avoid obstacles and collect items. This represents the issue of us running out of time in the real world with global warming. It shows that we do not have a lot of time, and the sooner we act, the better the chances we&#39;ll have on making an impact on global warming. |