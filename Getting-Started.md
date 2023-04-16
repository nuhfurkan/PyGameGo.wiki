## Install
```
To-do: Upload library to PyPl
```
- Create your main.py file (you may name your main file as you wish).
- In your main.py object create a function which will include your game object and initial arrangements of the game object.
- Below the function create a NextGame object.
- Call `bind` method of your NextGame object. Enter function created as your parameter.
- call `Start` method.

## Example main.py file
```
from navigate import Navigator
from colors import Color
from player import Player
from objects import Circle
from interactives import RectangleButton
from game import Game
from nextgame import NextGame

def gameFunc(self):
    # Name here is the title of the game screen
    myGame = Game("some name")

    myUfo = Player(10, 10, "images/ufo.png")

    myRect = RectangleButton(300, 300, 150, 150)
    myRect.set_img("images/ufo.png")
    print(type(myRect))
    def buttononhoverfunc():
        myRect.color = Color(r=255, b=0, g=0).get_color()
        pass
    myRect.onHover(buttononhoverfunc)
    myCircle = Circle(150, 150, 25)

    myGame.add_elem(myCircle)
    myGame.add_interactive(myRect)
    myGame.add_player(myUfo)

    myGame.StartGame()

# Name here is the title of the navigation
myNextGame = NextGame("test")
myNextGame.bind(gameFunc)
myNextGame.start()
```
Note: You can find the code up there in the master branch, `main.py`.