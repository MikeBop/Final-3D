# GDIM 31 Final: 3D
## Devlogs
### Milestone 1
1. My largest technical problem for milestone 1 was player collision with the terrain and preventing double jumping. At first my character would fall through the terrain upon spawning. This was because I utilized minigame 7's transform.Translate movement code which directly moved the player object instead of interacting with the terrain's physics. I also applied an incorrect collider to my character. After looking through class slides, I eventually tried switching to using rigidbody's linearVelocity to move the player and added the correct collider(capsule collider). I think this part confused me the most because the only other time I've worked with terrain in this class was from minigame-5 which used navmesh to traverse rather than having the player use the rigidbody to move. 

For double jumping I was able to quickly figure out I needed to tag the terrain as "Ground" and use the "OnCollisionEnter" method to check
if what the player touched was indeed ground. Then I would set the _isGrounded variable to true which would allow the player to jump and viseversa wouldn't if it was false. 

### Milestone 2
TODO.

## Playtesting Reports
### Milestone 1
#### Report 1
Hello, I've playtested your game. I think your use of the stone and dirt textures for the mountains looks very nice, it also serves as a nice barrier around the map. You seem to have everything required for milestone 1. 

A few potential issues I've found were.

1. The timer text on the top right changes its position if the float number is too long, you might want to consider turning it into an integer.
2. The mountains surrounding the map seem to have some weird collision issues. I rammed into one with my katamari and it got stuck under the map.
3. Near the large house I randomly fell through the map when collecting and dropping items. I'm not sure if the floor is too thin or something.

#### Report 2
Hello I've playtested your game.

First off I like your modification to allow the katamari to pick up obstacles and to treat any larger object as an obstacle. 

Only "bugs" I found were.

1. Player can sudo double jump. (They remain hovered slightly longer in the air if the player presses space again)
2. When the katamari collects the objects eventually I ran into a weird visual bug where the last picked up object would hover outside the katamari(regardless of its size) to the left. It would go to it's correct place inside the katamari after another object was picked up but that one would take it's place outside. 

### Milestone 2
#### Report 1
TODO.

#### Report 2
TODO.

## Open-Source Assets
- [Ground textures and skybox](https://assetstore.unity.com/packages/3d/environments/landscapes/mountain-stylized-fantasy-environment-307488)
- [Quirky animals and animations](https://assetstore.unity.com/packages/3d/characters/animals/quirky-series-free-animals-pack-178235)
- [Building and RPG objects](https://assetstore.unity.com/packages/3d/environments/landscapes/rpg-poly-pack-lite-148410)
- [Dust cloud texture](https://assetstore.unity.com/packages/vfx/particles/fire-explosions/free-stylized-smoke-effects-pack-226406)
- [Sound effects](https://assetstore.unity.com/packages/audio/sound-fx/rpg-essentials-sound-effects-free-227708)
- [Jazz music](https://freesound.org/people/Mrthenoronha/sounds/518918/)