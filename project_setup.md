## Setting up the project

In this short first part, we'll set up and organize the project.

jMonkeyEngine is not bound to any specific IDE or SDK and it can be used as any other java library.

We look for the '[initializer](https://jmonkeyengine.org/start/)' that JME3 offers to create projects.

### 1. When creating the project, a name is established as well as its domain (initial package that uses java).
<img src="https://github.com/JNightRide/jMe3GL2-examples/blob/master/wiki_resource/01.png" width="1500" />

### 2. Select the platform
<img src="https://github.com/JNightRide/jMe3GL2-examples/blob/master/wiki_resource/02.png" width="1500" />

### 3. Select the following libraries
<img src="https://github.com/JNightRide/jMe3GL2-examples/blob/master/wiki_resource/03.png" width="1500" />

### 4. In option "*Other Community Libraries*", select.
<img src="https://github.com/JNightRide/jMe3GL2-examples/blob/master/wiki_resource/04.png" width="1500" />

### 5. Download the project.
<img src="https://github.com/JNightRide/jMe3GL2-examples/blob/master/wiki_resource/05.png" width="1500" />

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

## Organizing the project

It is very important that the project has a defined structure (organized).

For this game we will use 3 packages: `e.g.dodgethecreeps`, `e.g.dodgethecreeps.game` and `ande.g.dodgethecreeps.screen`.

Downloaded resources are placed in the following folders:
1. **Music and sounds**: -> resources/Sounds
2. **Sprites**: -> resources/Textures
3. **Font**: -> resources/Interface/Fonts

***
[Next](https://github.com/JNightRide/jMe3GL2-examples/wiki/player_scene)