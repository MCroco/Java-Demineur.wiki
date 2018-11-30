For showing the child table we need methods that permit to show  the boxes that are chosen by checking the value in the mother table and putting the value in the table shown to the user.

### The steps in this class : 

1. Choose the different level that you want to play for.

You have the choice between : 

* Facile - easy : a grid 10-15 with 10 bombs
* Moyen - middle : a grid 20-30 with 40 bombs
* Badasse : a grid 30 50 with 250
* Exit : sortir du jeu

2. Asks the user to enter the coordinates of the box that he wants to unveil or if he wants to put a flag.

* a flag is chosen the ^ symbol will be put in the specific box
* a box is chosen so a further verification has to be done

3. If it is a bomb the game is ended.

4. If it is a number it will show the number a the same coordinates as in the mother table.

5. If it is a zero it will check the boxes around for verifying if there are other zeros around.

6. Once all the zero are shown it will make a check to put the numbers near the zeros.

7. At the end, it the number of boxes that are still unveiled equals to the number of bombs defined at the beginning it shows that the player won.