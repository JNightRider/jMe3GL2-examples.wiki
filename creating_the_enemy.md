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