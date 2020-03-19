In a game, there are multiple __Entities__ that interract with other __Entities__.<br>
Each __Entity__ is represented by a __Sprite__. A __Sprite__ can have multiple __Animations__.

If we take the example of a platformer game : the player can walk, jump, crouch, die. Those
are Animations of the player Sprite. The player can also hit monsters, collect coins, etc.<br>
Player, monsters and coins are Entities, and each one has a sprite with multiple animations.


### Entities

An Entity is an object with specific properties, it has :
 - a name
 - a sprite
 - animations
 - an animation state
 - a position (x and y)
 - a collision box
 - an update() method

All of these are implemented in the class `ge.BaseEntity` which should
be inherited by your custom entities.

The game engine also has a basic `ge.PlatformerEntity` class with gravity
and simple collision detection that you can use, other type of entities
will be added in the future.

Your are also encouraged to write your own entities for your specific needs.

### Sprites

`ge.Sprite` is a very simple class to describe a spritesheet.<br>
It has a name, a texture (sf.Texture) and animations (a dictionary of Anim objects).

### Animations

The class `ge.Anim` is used to describe __one__ animation. Thus, a `ge.Sprite` can have
multiple `ge.Anim`.

An animations is described by :
 - Animation frames : a list of `ge.Rect` for each keyframe of the animation
 - Frames duration : A list of int, the time in millisecond of each keyframe
 - Frames origin (optional) : A list of tuples, the origin position of each 
 keyframe (top left corner by default)
 - loop (optional): equals True by default, set it to False if the animation should stop
 after its last keyframe.
 
 
## Let's code

For this example, I will use a free sprite : https://rvros.itch.io/animated-pixel-hero.<br>
Let's focus on idle and run animations:<br>
[[img/adventurer.png]]<br>
Download the sprite sheet and save it as 'adventurer.png' in the assets folder

First, let's describe the sprite:
```python
adventurer_spr = ge.Sprite(
    name="Adventurer",
    texture=ge.Res.adventurer,
    anims= {
        "idle": ge.Anim(),
        "run": ge.Anim()
    }
)
```
_Note: every Sprite __must__ have a "idle" animation, it is the default state when the entity
is created_

Now, you need to describe the two animations.<br>
[[img/adventurer_frames.png]]<br>

Black rectangles are idle animation keyframes, and blue ones are for run animation.
The red dots are the origin of each frame.<br>
We need all of these informations to describe an animation.

A way to find the positions and sizes of the rectangle is to use the
selection tool of an image editor:
[[img/sprite_frame_trick.png]]

This way, you can directly read the position and size of the selection.

Now, we can fill the two animations in our code :
```python
adventurer_spr = ge.Sprite(
    name="Adventurer",
    texture=ge.Res.adventurer,
    anims= {
        "idle": ge.Anim(
            # frames rectangles
            [
                ge.Rect((14, 7), (19, 29)),
                ge.Rect((66, 6), (17, 30)),
                ge.Rect((115, 6), (19, 30)),
                ge.Rect((163, 7), (20, 29))
            ],
            # frames duration
            [ 299, 300, 300, 300],
            # frames origin
            [ (11, 29), (9, 30), (10, 30), (12, 29)],
        ),
        "run": ge.Anim(
            [
                ge.Rect((17, 45), (20, 28)),
                ge.Rect((66, 46), (20, 27)),
                ge.Rect((116, 48), (20, 25)),
                ge.Rect((167, 45), (23, 28)),
                ge.Rect((216, 46), (20, 27)),
                ge.Rect((266, 48), (20, 25)),
            ],
            [100, 100, 100, 100, 100, 100],
            [(12, 28), (15, 27), (15, 25), (13, 28), (14, 27), (15, 25)],
        )
    }
)
```

Finally, let's create an Entity with this sprite and add it to the scene.<br>
Don't forget to __update()__ your entities ! Otherwise you will no see the animation.

Here is the full code:
```python
import src.sfmlGameEngine as ge
from sfml import sf

class Game(ge.GameEngine):
    def __init__(self):
        super().__init__(title="My SFML Project", w_width=800, w_height=450,
                        v_width=250, v_height=140.6, fps=60)
        ge.Res.load()
        # creating a sprite
        adventurer_spr = ge.Sprite(
            name="Adventurer",
            texture=ge.Res.adventurer,
            anims= {
                "idle": ge.Anim(
                    [
                        ge.Rect((14, 7), (19, 29)),
                        ge.Rect((66, 6), (17, 30)),
                        ge.Rect((115, 6), (19, 30)),
                        ge.Rect((163, 7), (20, 29))
                    ],
                    # frames duration
                    [ 299, 300, 300, 300],
                    # frames origin
                    [ (11, 29), (9, 30), (10, 30), (12, 29)],
                ),
                "run": ge.Anim(
                    [
                        ge.Rect((17, 45), (20, 28)),
                        ge.Rect((66, 46), (20, 27)),
                        ge.Rect((116, 48), (20, 25)),
                        ge.Rect((167, 45), (23, 28)),
                        ge.Rect((216, 46), (20, 27)),
                        ge.Rect((266, 48), (20, 25)),
                    ],
                    [100, 100, 100, 100, 100, 100],
                    [(12, 28), (15, 27), (15, 25), (13, 28), (14, 27), (15, 25)],
                )
            }
        )
        self.player = ge.entities.BaseEntity(adventurer_spr)
        self.player.position = (50, 50)

        self.scene.add_layer(ge.Layer("ent", self.player), order=0)

        self.game_camera.scene = self.scene

        self.debug = False


    def event_handler(self, event):
        if event == sf.Event.KEY_PRESSED:
            if event['code'] == ge.Keyboard.ESCAPE:
                self.window.close()

    def update(self):
        super().update()
        if ge.Keyboard.is_key_pressed(ge.Keyboard.SPACE):
            self.player.state = "run"
        else:
            self.player.state = "idle"
        # dt is the delta time, Entities need dt to update
        self.player.update(self.dt)
```

As you can see, it is not very readable to define all your
sprites in `Game.__init__`, it is better to define them in 
another file (e.g. `sprites.py` ) and import them.


<br>
 
 ***
<- [[Scenes, Layers and Camera]] | [[Tiled Maps]] ->
