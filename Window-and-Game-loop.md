## Window parameters

ge.GameEngine.\_\_init\_\_ takes a bunch of arguments :
 - title (_str_) : title of your window
 - w_width (_int_) : window width
 - w_height (_int_) : window height
 - v_width (_int_) : game camera width
 - v_height (_int_) : game camera height
 - fps (_int_) : desired fps (you'll never obtain exactly this value)

Let's go back to `game.py`, and add some parameters to the window : 
```python
# src/game.py
import src.sfmlGameEngine as ge

class Game(ge.GameEngine):
    def __init__(self):
        super().__init__(title="My SFML Project", w_width=1200, w_height=675, fps=100)
        # you can change sfml RenderWindow properties (see SFML documentation)
        # by accessing self.window 
        self.window.key_repeat_enabled = False
        self.window.vertical_synchronization = True
```

## The Game Loop

The game loop is started when you call the `run()` method. What it does :
```python
while window.is_open : 
    for event in window.events :
          self.event_handler(event)
    self.update()
    self.render()
```
All of this is done under the hood, and you don't have to write it. You only have to write your own `event_handler()`
and `update()` methods

### Event handler

The event handler lets you interact with any window, keyboard, mouse or joystick event.

In your project's `game.py`, let's add this method:
```python
# src/game.py
import src.sfmlGameEngine as ge
from sfml import sf

class Game(ge.GameEngine):
    def __init__(self):
        super().__init__(title="My SFML Project", w_width=1200, w_height=675, fps=100)
        # you can change sfml RenderWindow properties (see SFML documentation)
        # by accessing self.window 
        self.window.key_repeat_enabled = False
        self.window.vertical_synchronization = True

    def event_handler(self, event):
        if event == sf.Event.KEY_PRESSED:
            if event['code'] == ge.Keyboard.ESCAPE:
                self.window.close()
            elif event['code'] == ge.Keyboard.Q:
                print('Q key pressed')
```
You can run `main.py` and press Q , the message will be printed. Press Escape to close the window.
You can find a full list of events in SFML documentation.

### Update

The `update()` method is called every frame. In this method, you write most of your game logic (moving sprites, playing a sound, doing a transformation ...).

For now, we don't have any sprites, but we can still use it, add the following code to your `Game` class :
```python
    def update(self):
        # never forget to call parent's update() !!
        super().update()

        # this will be printed every frame
        print("Updating game !")
```

### Render

The `render()` method is called every frame, immediately after `update()`. It automatically draws your game scenes on the window.

__You are not supposed to override or overload it !__

 <br>
 
 ***
<- [[Get Started]] | [[Resource Loader and Manager]] ->