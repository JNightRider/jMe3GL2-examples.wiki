# Finishing up

We have now completed all the functionality for our game. Below are some remaining steps to add a bit more "juice" to improve the game experience.

Feel free to expand the gameplay with your own ideas.

## Sound effects

Sound and music can be the single most effective way to add appeal to the game experience. In your game's _assets_ folder, you have two sound files: "House_In_a_Forest_Loop.ogg" for background music, and "gameover.wav" for when the player loses.

- Open class `GameSceneAppState`, create the following variables:
```java
....
private AudioNode deathSound;
private AudioNode music;
...
```

- Initialize the sound nodes as follows in the overridden method `initialize(Application app)`:
```java
@Override
protected void initialize(Application app) {
...
    //----------------------------------------------------------------------
    //                              AUDIO
    //----------------------------------------------------------------------
    AssetManager assetManager = application.getAssetManager();
    music = new AudioNode(assetManager.loadAudio("Sounds/House_In_a_Forest_Loop.ogg"), new AudioKey("Music", true));
    music.setPositional(false);
    music.setDirectional(false);
    music.setLooping(true);

    deathSound = new AudioNode(assetManager.loadAudio("Sounds/gameover.wav"), new AudioKey("DeadthSound", false));
    deathSound.setPositional(false);
    deathSound.setDirectional(false);
    deathSound.setLooping(false);
}
```

- To play the music, add `music.play()` in the `onEnable()` function and `music.stop()` in the `gameOver()` function. Finally, add `deathSound.playInstance()` in the game_over() function.
```java
@Override
public void gameOver() {
...
    music.stop();
    deathSound.playInstance();
...
}

@Override
protected void onEnable() {
...
    music.play();
...
}
```

## Last preparations

You may have an information screen on the screen and it is unprofessional to show the physical shapes that bodies have. Open class 'Dodgethecreeps'

In method `simpleInitApp()`:
```java
@Override
public void simpleInitApp() {
    setDisplayFps(false);
    setDisplayStatView(false);
...
    dyn4jAppState.setDebugEnabled(false);
...
}
```


And with that, you completed your first 2D game in **JME3** with the help of the **jMe3GL2** library.

Congratulations!

There's still much to learn, but you can take a moment to appreciate what you achieved.

This entire series of tutorials is thanks to the **Godot** documentation. Maybe this game is just a version for another engine, don't stop there; In the 2D world with JME3 I was able to go further. Your only limit is your imagination

### See also
* [jMonkeyEngine](https://jmonkeyengine.org/)
* [Dyn4j](https://dyn4j.org/)
* [Godot](https://godotengine.org/)

Project source code: [__link__](https://github.com/JNightRide/jMe3GL2-examples/tree/master/dodge_the_creeps)


***
[Previous](https://github.com/JNightRide/jMe3GL2-examples/wiki/heads_up_display)