Welcome to the Build With Blocks Game wiki!

Here I will descrive and anotate items about this project in free style and structure.

Above we have a list of near changes that I want to do:
* Implement another way to paint and repaint blocks 
* Enlarge the view to more tnen main area pixes. A Scrollbox or another way to navidate resolve the limitation of space.


Prints of my tester Thomas in action:

future prints 


About the available blocks:

Any block that you want can be added as a imagem in a especial folder:

![image](https://user-images.githubusercontent.com/36503891/210795637-4fdc29d1-b91d-42dc-bb33-a2e04ef2dc6b.png)


Note that if a file with the name of image and extension .pas has found, will be executed has a pascal script, with some especial functions and procedures provided by the internal motion engine.

![image](https://user-images.githubusercontent.com/36503891/210795757-3868c0f7-d638-4c31-b2dd-caec0402291b.png)

In the example below the expecial functions are:
* born(): Init the script in trhe engine and return the ID that need to be passed into another functions.
* read(): REad a propert integer by name
* log(): Send a log message to game (has showed in command log in main window)
* putBlock(): put a block in the current position
* move(): Move to x,y,z position

![image](https://user-images.githubusercontent.com/36503891/210796690-aafc5054-32c0-45ab-8cb4-77b1e4eb2d65.png)

To more detains go to [Motion Scripts](https://github.com/maxback/BbuildwithBlocksGame/wiki/Motion-Scripts)