# The main game scene

Now it's time to bring everything we did together into a playable game scene.

Open class `GameSceneAppState`

- Create the following variables (timers - `jme3gl2.util.Timer`).
```java
...
private Timer mobTimer,     // Enemy timer; Manage the spawn time of enemies.
              scoreTimer,   // Score timer; Manage time to earn a score.
              startTimer,   // Manage some preparation time before starting the game.
              messageTimer; // Timer to display a "Game Over" message
...
```

- Create the following tasks for the timers:
```java
...
private final TimerTask _on_MobTimer_timeout = () -> {
};

private final TimerTask _on_ScoreTimer_timeout = () -> {
};

private final TimerTask _on_StartTimer_timeou = () -> {
};

private final TimerTask _on_MessageTimer_timeout = () -> {
};
...
```

- Initialize all timers. In method `initialize(Application app)`
```java
...
mobTimer     = timerAppState.attachTimer("MobTimer",     new Timer(0.5F).attachTask(_on_MobTimer_timeout), 0.60F);
scoreTimer   = timerAppState.attachTimer("ScoreTimer",   new Timer(0.75F).attachTask(_on_ScoreTimer_timeout), 0.60F);
startTimer   = timerAppState.attachTimer("StartTimer",   new Timer(1.05F).attachTask(_on_StartTimer_timeou), 0.60F);
messageTimer = timerAppState.attachTimer("MessageTimer", new Timer(1.0F).attachTask(_on_MessageTimer_timeout), 0.60F);
...
```

## Spawning mobs

Create a new class `MobSpawnLocation` in package `e.g.dodgethecreeps.game`.
```java
package e.g.dodgethecreeps.game;
...
public final class MobSpawnLocation {

    class Line {

        Vector2 start;
        Vector2 end;

        public Line(Vector2 start, Vector2 end) {
            this.start = start;
            this.end = end;
        }
    }

    private final List<Line> paths = new ArrayList<>();

    public MobSpawnLocation() {
    }

    public void add(Vector2 p1, Vector2 p2) {
        this.paths.add(new Line(p1, p2));
    }
    
    public Vector2 getRandomPath() {
        int lenght = this.paths.size();
        int index  = (int) (Math.random() * lenght);

        if (index >= lenght) {
            index = lenght - 1;
        }

        Line line = this.paths.get(index);
        if (line == null) {
            return new Vector2();
        }

        double x, y;
        if (line.start.y == line.end.y) {
            x = ThreadLocalRandom.current().nextDouble(Math.min(line.start.x, line.end.x), Math.max(line.start.x, line.end.x));
            y = line.start.y;
        } else {
            x = line.start.x;
            y = ThreadLocalRandom.current().nextDouble(Math.min(line.start.y, line.end.y), Math.max(line.start.y, line.end.y));
        }
        return new Vector2(x, y);
    }
}
```
This class will help generate random locations where enemy `Mob` appear.


- In class `GameSceneAppState`, method `initialize(Application app)`; Draw the path clockwise.

```java
...
Camera cam = application.getCamera();
mobSpawnLocation = new MobSpawnLocation();
mobSpawnLocation.add(new Vector2(cam.getFrustumLeft(), cam.getFrustumTop()), 
                     new Vector2(cam.getFrustumRight(), cam.getFrustumTop()));
        
mobSpawnLocation.add(new Vector2(cam.getFrustumRight(), cam.getFrustumTop()),
                     new Vector2(cam.getFrustumRight(), cam.getFrustumBottom()));
        
mobSpawnLocation.add(new Vector2(cam.getFrustumRight(), cam.getFrustumBottom()),
                     new Vector2(cam.getFrustumLeft(), cam.getFrustumBottom()));
        
mobSpawnLocation.add(new Vector2(cam.getFrustumLeft(), cam.getFrustumBottom()),
                     new Vector2(cam.getFrustumLeft(), cam.getFrustumTop()));
...
```
> Don't forget to declare `MobSpawnLocation mobSpawnLocation` as a global variable.

- In `_on_MobTimer_timeout()`, we will create a mob instance, pick a random starting location along the `MobSpawnLocation`, and set the mob in motion. We'll pick a random value between 1.50 and 2.50 for how fast each mob will move (it would be boring if they were all moving at the same speed).

```java
Mob mob = Mob.getNewInstanceMob((Dodgethecreeps) getApplication());
        
Vector2 position = mobSpawnLocation.getRandomPath();
        
double direction = position.getDirection() + Math.PI;
direction += ThreadLocalRandom.current().nextDouble(-Math.PI / 4.0, Math.PI / 4.0);   
        
mob.getTransform().rotate(direction);
mob.getTransform().setTranslation(position);
        
Vector2 velocity = new Vector2(ThreadLocalRandom.current().nextDouble(1.50, 2.50), 0.0);
mob.setLinearVelocity(velocity.rotate(direction));
        
dyn4jAppState.getPhysicsSpace().addBody(mob);
rootNode.attachChild(mob.getJmeObject());
        
mobTimer.reset();
```
> **NOTE**: Don't forget to restart the timer with `mobTimer.reset()`, to avoid an infinite repetition of this task.

## Testing the scene

Before trying the game, we must first start the timers.

- Create the following global variables:
```java
...
private int score = 0;
...
```

- When the game state is enabled, the first timer starts and tells the player to prepare.
```java
@Override
protected void onEnable() {
...
    score = 0;
    player.setEnabled(false);
    startTimer.start();
...
}
```

- The `_on_StartTimer_timeou` task is where you start the game logic.
```java
private final TimerTask _on_StartTimer_timeou = () -> {
    player.setEnabled(true);

    mobTimer.start();
    scoreTimer.start();

    startTimer.stop();
};
```

- Every second (approximately) the player must gain a point, task `_on_ScoreTimer_timeout()` performs this point increase.
```java
private final TimerTask _on_ScoreTimer_timeout = () -> {
    score += 1;
    scoreTimer.reset();
};
```

If you run the game you will be able to see how the enemies appear, however you cannot lose yet. To solve this problem, open class `Player` and code the following:


```java
private final StepListener<PhysicsBody2D> _on_Step_Listener = new StepListenerAdapter<>() {
    @Override
    public void begin(TimeStep step, PhysicsWorld<PhysicsBody2D, ?> world) {
        List<ContactConstraint<PhysicsBody2D>> contacts = world.getContacts(Player.this);
        for (final ContactConstraint<PhysicsBody2D> cc : contacts) {
             PhysicsBody2D otherBody = cc.getOtherBody(Player.this);

              if (otherBody instanceof Mob) {
                app.enqueue(() -> {
                    queueFree();
                    return null;
                });
                break;
            }
        }
    }
};
```

This code checks whether the body in contact is an instance of the enemy class; if so, release all resources.
```java
...
if (otherBody instanceof Mob) {
    app.enqueue(() -> {
        queueFree();
        return null;
    });
    break;
}
...
```

Upon colliding with an enemy, the player character now disappears from the screen.

## Code 

At the moment your code should look similar to the following:

```java
package e.g.dodgethecreeps.screen;
...
public class GameSceneAppState extends AbstractScreen {

    private Dyn4jAppState<PhysicsBody2D> dyn4jAppState;
    private TimerAppState timerAppState;
    private Player player;
    private Node rootNode;

    private MobSpawnLocation mobSpawnLocation;
    private Timer mobTimer,     // Enemy timer; Manage the spawn time of enemies.
                  scoreTimer,   // Score timer; Manage time to earn a score.
                  startTimer,   // Manage some preparation time before starting the game.
                  messageTimer; // Timer to display a "Game Over" message

    private int score = 0;

    @Override
    protected void initialize(Application app) {
        super.initialize(app);
        Dodgethecreeps application = (Dodgethecreeps) app;

        rootNode = new Node("MyRootNode");
        application.getRootNode().attachChild(rootNode);

        dyn4jAppState = getState(Dyn4jAppState.class);
        timerAppState = getState(TimerAppState.class);

        mobTimer     = timerAppState.attachTimer("MobTimer",     new Timer(0.5F).attachTask(_on_MobTimer_timeout), 0.60F);
        scoreTimer   = timerAppState.attachTimer("ScoreTimer",   new Timer(0.75F).attachTask(_on_ScoreTimer_timeout), 0.60F);
        startTimer   = timerAppState.attachTimer("StartTimer",   new Timer(1.05F).attachTask(_on_StartTimer_timeou), 0.60F);
        messageTimer = timerAppState.attachTimer("MessageTimer", new Timer(1.0F).attachTask(_on_MessageTimer_timeout), 0.60F);

        Camera cam = application.getCamera();
        mobSpawnLocation = new MobSpawnLocation();
        mobSpawnLocation.add(new Vector2(cam.getFrustumLeft(), cam.getFrustumTop()),
                             new Vector2(cam.getFrustumRight(), cam.getFrustumTop()));

        mobSpawnLocation.add(new Vector2(cam.getFrustumRight(), cam.getFrustumTop()),
                             new Vector2(cam.getFrustumRight(), cam.getFrustumBottom()));

        mobSpawnLocation.add(new Vector2(cam.getFrustumRight(), cam.getFrustumBottom()),
                             new Vector2(cam.getFrustumLeft(), cam.getFrustumBottom()));

        mobSpawnLocation.add(new Vector2(cam.getFrustumLeft(), cam.getFrustumBottom()),
                             new Vector2(cam.getFrustumLeft(), cam.getFrustumTop()));
    }

    private final TimerTask _on_MobTimer_timeout = () -> {
        Mob mob = Mob.getNewInstanceMob((Dodgethecreeps) getApplication());

        Vector2 position = mobSpawnLocation.getRandomPath();

        double direction = position.getDirection() + Math.PI;
        direction += ThreadLocalRandom.current().nextDouble(-Math.PI / 4.0, Math.PI / 4.0);

        mob.getTransform().rotate(direction);
        mob.getTransform().setTranslation(position);

        Vector2 velocity = new Vector2(ThreadLocalRandom.current().nextDouble(1.50, 2.50), 0.0);
        mob.setLinearVelocity(velocity.rotate(direction));

        dyn4jAppState.getPhysicsSpace().addBody(mob);
        rootNode.attachChild(mob.getJmeObject());

        mobTimer.reset();
    };

    private final TimerTask _on_ScoreTimer_timeout = () -> {
        score += 1;
        scoreTimer.reset();
    };

    private final TimerTask _on_StartTimer_timeou = () -> {
        player.setEnabled(true);

        mobTimer.start();
        scoreTimer.start();

        startTimer.stop();
    };

    private final TimerTask _on_MessageTimer_timeout = () -> {

    };

    public void gameOver() {

    }

    @Override
    protected void onEnable() {
        super.onEnable();
        score = 0;

        player = Player.getNewInstancePlayer((Dodgethecreeps) getApplication());
        player.translate(0, -1.5);
        player.setEnabled(false);

        dyn4jAppState.getPhysicsSpace().addBody(player);
        rootNode.attachChild(player.getJmeObject());

        startTimer.start();
    }

    @Override
    protected void onDisable() {
        super.onDisable();
        World<PhysicsBody2D> world = dyn4jAppState.getPhysicsSpace().getPhysicsWorld();
        if (world != null) {
            world.removeAllBodies();
        }
        rootNode.detachAllChildren();
    }
}
```

***
[Previous](https://github.com/JNightRide/jMe3GL2-examples/wiki/creating_the_enemy) - [Next](https://github.com/JNightRide/jMe3GL2-examples/wiki/heads_up_display)