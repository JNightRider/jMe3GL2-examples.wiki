## Setting up the project

In this short first part, we'll set up and organize the project.

jMonkeyEngine is not bound to any specific IDE or SDK and it can be used as any other java library.

Enter the official '[initializer](https://jmonkeyengine.org/start/)' page offered by JME3 to create projects.

### 1. When creating the project, a name is established as well as its domain (initial package that uses java).
<img src="https://github.com/JNightRider/jMe3GL2-examples/blob/master/wiki_resource/01.png" width="1500" />

### 2. Select the platform
<img src="https://github.com/JNightRider/jMe3GL2-examples/blob/master/wiki_resource/02.png" width="1500" />

### 3. Select the following libraries
<img src="https://github.com/JNightRider/jMe3GL2-examples/blob/master/wiki_resource/03.png" width="1500" />

### 4. In option "*Other Community Libraries*", select.
<img src="https://github.com/JNightRider/jMe3GL2-examples/blob/master/wiki_resource/04.png" width="1500" />

### 5. Download the project.
<img src="https://github.com/JNightRider/jMe3GL2-examples/blob/master/wiki_resource/05.png" width="1500" />

## Gradle

### Libraries

Download the libraries and add them as a local dependency:
- [jMe3GL2](https://github.com/JNightRider/jMe3GL2/releases/tag/v3.1.0)
- [jMe3HUDL](https://github.com/JNightRider/jMe3HUDL/releases/tag/v1.0.0)

### Repositories

Create a new folder in your project root directory with name 'lib' and edit the repository settings

```gradle
repositories {
...
    maven { url "https://jitpack.io"  }
    // to find libraries in the project's "lib" directory
    flatDir { dirs "${rootProject.projectDir}/lib" }
...
}
```

### Dependencies

Don't forget to add the dependencies: **jMe3GL2**, **jMe3HUDL** and **Dyn4j** (_jMe3GL2_ does not include it as an API)
```gradle
dependencies {
...
// jMe3GL2
implementation 'com.github.JNightRider.jMe3GL2:jMe3GL2-core:3.1.0'
implementation 'com.github.JNightRider.jMe3GL2:jMe3GL2-jawt:3.1.0'
implementation 'com.github.JNightRider.jMe3GL2:jMe3GL2-dyn4j:3.1.0'
implementation 'com.github.JNightRider.jMe3GL2:jMe3GL2-plugins:3.1.0'
implementation 'org.dyn4j:dyn4j:5.0.2'

// local
implementation name: 'jMe3HUDL-1.0-SNAPSHOT'
...
}
```

## Organizing the project

It is very important that the project has a defined structure (organized).

For this game we will use 3 packages: `e.g.dodgethecreeps`, `e.g.dodgethecreeps.game` and `ande.g.dodgethecreeps.screen`.

Downloaded resources are placed in the following folders:
1. **Music and sounds**: -> resources/Sounds
2. **Sprites**: -> resources/Textures
3. **Font**: -> resources/Interface/Fonts
4. **Icons (Desktop)**: -> resources/Interface/Icons

<img src="https://github.com/JNightRider/jMe3GL2-examples/blob/master/wiki_resource/pro_dir_01.png" height="550" />
<img src="https://github.com/JNightRider/jMe3GL2-examples/blob/master/wiki_resource/pro_dir_02.png" height="550" />

## Set up project (code)

This game is designed for portrait mode, so we need to adjust the size of the game window.

Open the only class that has the project (Find the `main` method).

```java
Dodgethecreeps app = new Dodgethecreeps();

AppSettings settings = new AppSettings(true);
settings.setGammaCorrection(false);
        
// set "Width" to 480 and "Height" to 720.
settings.setResolution(480, 720);
        
app.setSettings(settings);
app.setShowSettings(false); //Settings dialog not supported on mac
app.start();
```
Set a window title and icon (Only valid in desktop games).

```java
...
// Set a title for the window and an icon.
settings.setTitle("Dodge the Creeps");
try {
    settings.setIcons(new Image[] {
        ImageIO.read(JmeSystem.getResource("/Interface/Icons/icon_x120.png")),
        ImageIO.read(JmeSystem.getResource("/Interface/Icons/icon_x186.png")),
        ImageIO.read(JmeSystem.getResource("/Interface/Icons/icon_x80.png")),
        ImageIO.read(JmeSystem.getResource("/Interface/Icons/icon_x25.png"))
    });
} catch (IOException e) { }
...
```

## Game states

For this game, we initialize the **jMe3GL2** library as follows.

```java
// The physical state is initialized.
Dyn4jAppState<PhysicsBody2D> dyn4jAppState = new Dyn4jAppState<>(ThreadingType.PARALLEL);
dyn4jAppState.setDebugEnabled(true);
stateManager.attach(dyn4jAppState);
        
// Set the camera to 2D, with a distance of 5 units.
Camera2DRenderer camera2DRenderer = new Camera2DRenderer(Camera2DRenderer.GLRendererType.GLX_25D, 5.0F, 0.01F);
camera2DRenderer.setUnitComparator(Vector3f.UNIT_Z, UnitComparator.UType.World, RenderQueue.Bucket.Transparent);
stateManager.attach(camera2DRenderer);
        
// auxiliary states
TimerAppState timerAppState = new TimerAppState();
stateManager.attach(timerAppState);
```

For now activate the physics engine debugger, this is useful when we want to see what shapes physical bodies have.
```java
...
dyn4jAppState.setDebugEnabled(boolean);
...
```

## Game background

Use a custom green color as the background for this game.

```java
// set the background color, a type of green.
viewPort.setBackgroundColor(new ColorRGBA(0.224f, 0.427f, 0.439f, 1.0f));
```

## Initialize the GUI

This project uses Lemur for user interfaces.
- [Lemur Wiki](https://github.com/jMonkeyEngine-Contributions/Lemur/wiki)

### Custom theme

A custom theme is used for this game. Create a new class in package `e.g.dodgethecreeps` as follows:

```java
public final class LemurGuiStyle {
    public static void loadAppStyle(AssetManager assetManager) {
        Styles styles = GuiGlobals.getInstance().getStyles();

        Attributes attrs;
        TbtQuadBackgroundComponent gradient = TbtQuadBackgroundComponent.create(
                "/com/simsilica/lemur/icons/bordered-gradient.png",
                1, 1, 1, 126, 126,
                1f, false);

        attrs = styles.getSelector("StartButton", "glass");

        attrs.set("color", new ColorRGBA(0.878f, 0.878f, 0.878f, 1));
        attrs.set("background", gradient.clone());
        ((TbtQuadBackgroundComponent) attrs.get("background")).setColor(new ColorRGBA(0.298f, 0.282f, 0.333f, 0.8f));
        attrs.set("insets", new Insets3f(2, 2, 2, 2));
    }
}
```

### Initialize Lemur

Initialize the lemur library with a custom theme

```java
...
// Initialize the globals access so that the default
// components can find what they need.
GuiGlobals.initialize(this);
        
// Set 'glass' as the default style when not specified
GuiGlobals.getInstance().getStyles().setDefaultStyle("glass");
LemurGuiStyle.loadAppStyle(assetManager);
...
```

## Last preparations

Create a method to return the game application settings:
```java
public AppSettings getSettings() {
    return settings;
}
```
## Final code

At the moment your code should look similar to the following:
```java
package e.g.dodgethecreeps;

import com.jme3.app.SimpleApplication;
import com.jme3.math.ColorRGBA;
import com.jme3.math.Vector3f;
import com.jme3.renderer.queue.RenderQueue;
import com.jme3.system.AppSettings;
import com.jme3.system.JmeSystem;
import com.simsilica.lemur.GuiGlobals;

import e.g.dodgethecreeps.screen.MainSceneAppState;
import e.g.dodgethecreeps.screen.GameSceneAppState;

import java.awt.Image;
import java.io.IOException;
import javax.imageio.ImageIO;

import org.je3gl.physics.Dyn4jAppState;
import org.je3gl.physics.ThreadingType;
import org.je3gl.physics.control.PhysicsBody2D;
import org.je3gl.renderer.Camera2DRenderer;
import org.je3gl.renderer.UnitComparator;
import org.je3gl.util.TimerAppState;

public final class Dodgethecreeps extends SimpleApplication {

    public static void main(String[] args) {
        Dodgethecreeps app = new Dodgethecreeps();
        
        // This game is designed for portrait mode, so we need to adjust the 
        // size of the game window.
        AppSettings settings = new AppSettings(true);
        settings.setGammaCorrection(false);
        
        // set "Width" to 480 and "Height" to 720.
        settings.setResolution(480, 720);
        
        // Set a title for the window and an icon.
        settings.setTitle("Dodge the Creeps");
        try {
            settings.setIcons(new Image[] {
                ImageIO.read(JmeSystem.getResource("/Interface/Icons/icon_x120.png")),
                ImageIO.read(JmeSystem.getResource("/Interface/Icons/icon_x186.png")),
                ImageIO.read(JmeSystem.getResource("/Interface/Icons/icon_x80.png")),
                ImageIO.read(JmeSystem.getResource("/Interface/Icons/icon_x25.png"))
            });
        } catch (IOException e) { }
        
        app.setSettings(settings);
        app.setShowSettings(false); //Settings dialog not supported on mac
        app.start();
    }

    @Override
    public void simpleInitApp() {        
        // Initialize the globals access so that the default
        // components can find what they need.
        GuiGlobals.initialize(this);
        
        // Set 'glass' as the default style when not specified
        GuiGlobals.getInstance().getStyles().setDefaultStyle("glass");
        LemurGuiStyle.loadAppStyle(assetManager);
        
        // The physical state is initialized.
        Dyn4jAppState<PhysicsBody2D> dyn4jAppState = new Dyn4jAppState<>(ThreadingType.PARALLEL);
        dyn4jAppState.setDebugEnabled(true);
        stateManager.attach(dyn4jAppState);
        
        // Set the camera to 2D, with a distance of 5 units.
        Camera2DRenderer camera2DRenderer = new Camera2DRenderer(Camera2DRenderer.GLRendererType.GLX_25D, 5.0F, 0.01F);
        camera2DRenderer.setUnitComparator(Vector3f.UNIT_Z, UnitComparator.UType.World, RenderQueue.Bucket.Transparent);
        stateManager.attach(camera2DRenderer);
        
        // auxiliary states
        TimerAppState timerAppState = new TimerAppState();
        stateManager.attach(timerAppState);
        
        // scene states; where the game is managed
        MainSceneAppState sceneAppState = new MainSceneAppState();
        GameSceneAppState gameAppState  = new GameSceneAppState();
        stateManager.attach(sceneAppState);
        stateManager.attach(gameAppState);
        
        // set the background color, a type of green.
        viewPort.setBackgroundColor(new ColorRGBA(0.224f, 0.427f, 0.439f, 1.0f));
    }

    public AppSettings getSettings() {
        return settings;
    }
}

```

***
[Previous](https://github.com/JNightRide/jMe3GL2-examples/wiki) - [Next](https://github.com/JNightRide/jMe3GL2-examples/wiki/player_scene)