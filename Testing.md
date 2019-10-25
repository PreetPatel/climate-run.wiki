# Description
Frequent testing was a key part of developing the Climate run game. It allowed us to ensure our game was functional, avoiding any unnecessary bugs. The primary form of testing undertaken was integration testing. This was done by running and playing the game to ensure it runs smoothly and that the newly introduced code did not introduce any unwanted faults. Before every commit and after every merge the game was tested to ensure the new features don't introduce any issues for the game.

## Integration Testing
Integration testing was used to ensure the any given scene was functioning as intended and that all assets within the scene function together correctly after new introductions. For example when a collectable is added to the spawning obstacles, the integration test is run to ensure it is spawned in the correct position and doesn't cause any visual issues with other elements.

## Play Testing
Play testing was also employed to test certain aspects which couldn't be handles through regular integration tests. This includes the feel of the app and quality of life features. This includes things such as load times, lag, difficulty, collectable spawning and more. These tests were used to see how the game feels so they typically weren't used to detect bugs but more adapt the game to make the playing experience more enjoyable.