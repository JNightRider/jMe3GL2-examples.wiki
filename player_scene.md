# Creating the player scene

With the project settings in place, we can start working on the player-controlled character.

The first thing is to create a parent state for the scenes.

## State

In package `e.g.dodgethecreeps.screen` create a class 'AbstractScreen' that inherits from `BaseAppState` (implement all abstract methods).

```java
package e.g.dodgethecreeps.screen;
...
public abstract class AbstractScreen extends BaseAppState {
...
}
```

Now that you have your main class, create a new class `GameSceneAppState` for the player scene state.

```java
package e.g.dodgethecreeps.screen;
...
public final class GameSceneAppState extends AbstractScreen {
...
}
```

Add the following states to the manager, open class `Dodgethecreeps` and find method `public void simpleInitApp()`.
```java
@Override
public void simpleInitApp() {
    ...
    // scene states; where the game is managed
    GameSceneAppState gameAppState  = new GameSceneAppState();
    stateManager.attach(gameAppState);
    ....
}
```

## Node structure

To start, in the `e.g.dodgethecreeps.game` package, create a new `Player` class for the player character's body and control.

```java
package e.g.dodgethecreeps.game;

...
public final class Player extends KinematicBody2D {
...
}
```

