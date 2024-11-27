# Creating the enemy

Now it's time to make the enemies our player will have to dodge. Their behavior will not be very complex: mobs will spawn randomly at the edges of the screen, choose a random direction, and move in a straight line.

We'll create a `Mob` class.

```java
package e.g.dodgethecreeps.game;
...
public class Mob extends RigidBody2D  {
}
```

For the constructor of this class, the camera of the scene will be requested as a parameter.
```java
...
public Mob(Camera cam) {
}
...
```

## Node setup

In the `Mob` class, generate a static method where the character models are configured.
```java
public static Mob getNewInstanceMob(Dodgethecreeps app) {
    AssetManager assetManager = app.getAssetManager();
    Material mat = MaterialUtilities.getUnshadedMaterialFromClassPath(assetManager, "Textures/enemyFlyingAlt_1.png");
    mat.setFloat("AlphaDiscardThreshold", 0.0F);
        
    Sprite sprite = new Sprite(1.5F, 1.5F);
    Geometry geom = new Geometry("Mob", sprite);
        
    geom.setMaterial(mat);
    geom.setQueueBucket(RenderQueue.Bucket.Transparent);
        
    Mob mob = new Mob(app.getCamera());
    geom.addControl(mob);
    return mob;
}
...
```

Define a mass for this new physical body. It will not be affected by the physics of the motor, regardless of its linear speed.

```java
...
mob.setMass(MassType.FIXED_LINEAR_VELOCITY);
...
```

Set up the AnimatedSprite like you did for the **player**. This time, we have 3 animations: **fly**, **swim**, and **walk**.
```java
...
AnimatedSprite2D as = new AnimatedSprite2D();
as.addAnimation("fly", new Texture[] {
        TextureUtilities.getTextureFromClassPath(assetManager, "Textures/enemyFlyingAlt_1.png"),
        TextureUtilities.getTextureFromClassPath(assetManager, "Textures/enemyFlyingAlt_2.png")
});
as.addAnimation("swim", new Texture[] {
        TextureUtilities.getTextureFromClassPath(assetManager, "Textures/enemySwimming_1.png"),
        TextureUtilities.getTextureFromClassPath(assetManager, "Textures/enemySwimming_2.png")
});
as.addAnimation("walk", new Texture[] {
        TextureUtilities.getTextureFromClassPath(assetManager, "Textures/enemyWalking_1.png"),
        TextureUtilities.getTextureFromClassPath(assetManager, "Textures/enemyWalking_2.png")
});
as.setAnimationSpeed(0.60f);
geom.addControl(as);
...
```
### Shape

For enemies, their bodies (Sprite) are very irregular; Therefore we have to create custom physical shapes. When the enemy has the "fly" animation, create a shape formed with 2 colliders. The others are simply a capsule.

- Create the variables to manage the physical forms of the body:
```java
...
/** Map with physical shapes. */
private final IntMap<List<BodyFixture>> bodyFixtures = new IntMap<>();
    
/** Index-animation. */
private int oldIndex;
...
```

- Create the following methods to handle physical shapes:
```java
...
private void addMapBodyFixture(int key, BodyFixture bf) {
    List<BodyFixture> bfs = this.bodyFixtures.get(key);
    if (bfs == null) {
        bfs = new ArrayList<>();
        this.bodyFixtures.put(key, bfs);
    }
    bfs.add(bf);
    addFixture(bf);
}

private void setMapBodyFixture(int key, boolean sensor) {
    List<BodyFixture> bfs = this.bodyFixtures.get(key);
    if (bfs == null) {
        return;
    }
    for (final BodyFixture bf : bfs) {
        bf.setSensor(sensor);
    }
}
...
```

In method `ready()`:

- Select a random animation
```java
...
String[] names = spatial.getControl(AnimatedSprite2D.class).getAnimations().toArray(new String[3]);
int rand = (int) (Math.random() * names.length);
if (rand >= names.length) {
    rand = names.length - 1;
}
...
```

- Generate body shapes:
```java
...
BodyFixture bf_def;
if ("fly".equals(names[rand])) {
    //------------------------------------------------------------------
    bf_def = new BodyFixture(GeometryUtilities.dyn4jCreateCircle(0.5));
    bf_def.setFilter(new LayerFilter(1));
    addMapBodyFixture(0, bf_def);
    //------------------------------------------------------------------


    //------------------------------------------------------------------
    bf_def = new BodyFixture(GeometryUtilities.dyn4jCreateCircle(0.3));
    bf_def.setFilter(new LayerFilter(1));
    bf_def.setSensor(true);
    addMapBodyFixture(1, bf_def);

    Capsule capsule = GeometryUtilities.dyn4jCreateCapsule(0.1, 1.5);
    capsule.translate(-0.2, 0);

    bf_def = new BodyFixture(capsule);
    bf_def.setFilter(new LayerFilter(1));
    bf_def.setSensor(true);
    addMapBodyFixture(1, bf_def);
    //------------------------------------------------------------------
} else {
    bf_def = new BodyFixture(GeometryUtilities.dyn4jCreateCapsule(1, 0.8));
    bf_def.setFilter(new LayerFilter(1));
    addMapBodyFixture(0, bf_def);
}
...
```

The "**fly**" animation has 3 physical forms for the enemy body, the first is independent; The last ones (2 and 3) work together.

To control which type of collider is activated, an animation change detector is used.

Place the following code inside "`if ('fly')`":
```java
...
spatial.getControl(AnimatedSprite2D.class).addAnimationChangeListener(new AnimationChangeListener<Spatial, SpriteAnimation2D, AnimatedSprite2D>() {
    @Override
    public void beforeAnimation2DChange(AnimationEvent<Spatial, SpriteAnimation2D, AnimatedSprite2D> animationEvent) {
        // nothing
    }

    @Override
    public void afterAnimation2DChange(AnimationEvent<Spatial, SpriteAnimation2D, AnimatedSprite2D> animationEvent) {
        setMapBodyFixture(oldIndex, true);
        setMapBodyFixture(animationEvent.getFrame(), false);
        oldIndex = animationEvent.getFrame();
    }
});
...
```

> Setting a `BodyFixture` as a sensor causes the physical shape to be disabled, but not the body.

- Activate the previously selected animation.

```java
...
spatial.getControl(AnimatedSprite2D.class).playAnimation(names[oldIndex = rand], 0.15F);
...
```

The last piece is to make the mobs delete themselves when they leave the screen. In method `physicsProcess()`:

```java
Vector2 pos = getTransform().getTranslation();
double x = pos.x, y = pos.y;
        
if (x < (cam.getFrustumLeft() - 1) 
        || x > (cam.getFrustumRight() + 1)) {
            
    physicsSpace.removeBody(this);
    spatial.removeFromParent();
} else if (y < (cam.getFrustumBottom() - 1) 
                || y > (cam.getFrustumTop() + 1)) {
            
    physicsSpace.removeBody(this);
    spatial.removeFromParent();
}
```

## Code

At the moment your code should look similar to the following:

```java
package e.g.dodgethecreeps.game;
...
public class Mob extends RigidBody2D {

    /** Camera scene. */
    private final Camera cam;

    /** Map with physical shapes. */
    private final IntMap<List<BodyFixture>> bodyFixtures = new IntMap<>();

    /** Index-animation. */
    private int oldIndex;

    public Mob(Camera cam) {
        this.cam = cam;
    }

    @Override
    public void ready() {
        String[] names = spatial.getControl(AnimatedSprite2D.class).getAnimations().toArray(new String[3]);
        int rand = (int) (Math.random() * names.length);
        if (rand >= names.length) {
            rand = names.length - 1;
        }

        BodyFixture bf_def;
        if ("fly".equals(names[rand])) {
            //------------------------------------------------------------------
            bf_def = new BodyFixture(GeometryUtilities.dyn4jCreateCircle(0.5));
            bf_def.setFilter(new LayerFilter(1));
            addMapBodyFixture(0, bf_def);
            //------------------------------------------------------------------


            //------------------------------------------------------------------
            bf_def = new BodyFixture(GeometryUtilities.dyn4jCreateCircle(0.3));
            bf_def.setFilter(new LayerFilter(1));
            bf_def.setSensor(true);
            addMapBodyFixture(1, bf_def);

            Capsule capsule = GeometryUtilities.dyn4jCreateCapsule(0.1, 1.5);
            capsule.translate(-0.2, 0);

            bf_def = new BodyFixture(capsule);
            bf_def.setFilter(new LayerFilter(1));
            bf_def.setSensor(true);
            addMapBodyFixture(1, bf_def);
            //------------------------------------------------------------------

            spatial.getControl(AnimatedSprite2D.class).addAnimationChangeListener(new AnimationChangeListener<Spatial, SpriteAnimation2D, AnimatedSprite2D>() {
                @Override
                public void beforeAnimation2DChange(AnimationEvent<Spatial, SpriteAnimation2D, AnimatedSprite2D> animationEvent) {
                    // nothing
                }

                @Override
                public void afterAnimation2DChange(AnimationEvent<Spatial, SpriteAnimation2D, AnimatedSprite2D> animationEvent) {
                    setMapBodyFixture(oldIndex, true);
                    setMapBodyFixture(animationEvent.getFrame(), false);
                    oldIndex = animationEvent.getFrame();
                }
            });
        } else {
            bf_def = new BodyFixture(GeometryUtilities.dyn4jCreateCapsule(1, 0.8));
            bf_def.setFilter(new LayerFilter(1));
            addMapBodyFixture(0, bf_def);
        }

        spatial.getControl(AnimatedSprite2D.class).playAnimation(names[oldIndex = rand], 0.15F);
    }

    private void addMapBodyFixture(int key, BodyFixture bf) {
        List<BodyFixture> bfs = this.bodyFixtures.get(key);
        if (bfs == null) {
            bfs = new ArrayList<>();
            this.bodyFixtures.put(key, bfs);
        }
        bfs.add(bf);
        addFixture(bf);
    }

    private void setMapBodyFixture(int key, boolean sensor) {
        List<BodyFixture> bfs = this.bodyFixtures.get(key);
        if (bfs == null) {
            return;
        }
        for (final BodyFixture bf : bfs) {
            bf.setSensor(sensor);
        }
    }

    @Override
    protected void physicsProcess(float delta) {
        Vector2 pos = getTransform().getTranslation();
        double x = pos.x, y = pos.y;

        if (x < (cam.getFrustumLeft() - 1)
                || x > (cam.getFrustumRight() + 1)) {

            physicsSpace.removeBody(this);
            spatial.removeFromParent();
        } else if (y < (cam.getFrustumBottom() - 1)
                || y > (cam.getFrustumTop() + 1)) {

            physicsSpace.removeBody(this);
            spatial.removeFromParent();
        }
    }

    public static Mob getNewInstanceMob(Dodgethecreeps app) {
        AssetManager assetManager = app.getAssetManager();
        Material mat = MaterialUtilities.getUnshadedMaterialFromClassPath(assetManager, "Textures/enemyFlyingAlt_1.png");
        mat.setFloat("AlphaDiscardThreshold", 0.0F);

        Sprite sprite = new Sprite(1.5F, 1.5F);
        Geometry geom = new Geometry("Mob", sprite);

        geom.setMaterial(mat);
        geom.setQueueBucket(RenderQueue.Bucket.Transparent);

        AnimatedSprite2D as = new AnimatedSprite2D();
        as.addAnimation("fly", new Texture[] {
                TextureUtilities.getTextureFromClassPath(assetManager, "Textures/enemyFlyingAlt_1.png"),
                TextureUtilities.getTextureFromClassPath(assetManager, "Textures/enemyFlyingAlt_2.png")
        });
        as.addAnimation("swim", new Texture[] {
                TextureUtilities.getTextureFromClassPath(assetManager, "Textures/enemySwimming_1.png"),
                TextureUtilities.getTextureFromClassPath(assetManager, "Textures/enemySwimming_2.png")
        });
        as.addAnimation("walk", new Texture[] {
                TextureUtilities.getTextureFromClassPath(assetManager, "Textures/enemyWalking_1.png"),
                TextureUtilities.getTextureFromClassPath(assetManager, "Textures/enemyWalking_2.png")
        });
        as.setAnimationSpeed(0.60f);

        Mob mob = new Mob(app.getCamera());
        mob.setMass(MassType.FIXED_LINEAR_VELOCITY);
        geom.addControl(as);
        geom.addControl(mob);
        return mob;
    }
}
```

***

[Previous](https://github.com/JNightRide/jMe3GL2-examples/wiki/coding_the_player) -  [Next](https://github.com/JNightRide/jMe3GL2-examples/wiki/main_game_scene)