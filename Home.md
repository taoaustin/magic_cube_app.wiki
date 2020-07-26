# Welcome to the SEG2105_A5-magic_cube_app wiki!
This magic cube app is a 2D implementation of a Magic Puzzle Cube (Rubik's cube) simulator including a timer to be used with the 2D cube. Imagine the "cube" to be an unfolded box.

The app also contains a mode where it is only a timer, which also provides a scramble for your physical puzzle cube.

This app is mostly intended for people who already know how to solve a puzzle cube since being 2D and unfolded makes it a bit unintuitive for the newbie.

## Notation
The "cube" has 6 faces and each face is denoted by a letter, **U**(p), **D**(own), **R**(right), **L**(left), **F**(ront), and **B**(ack). Shown as such:

          | B |                 
        =========                       
        L | U | R                       
        =========
          | F |
          =====
          | D |

For this app, the colors are as such: Orange will be **B**, Blue is **L**, Yellow is **U**, Green is **R**, Red is **F**, and White is **D** (the standard color scheme for the Rubik's cube)

For each face there are 3 possible moves, take face **R** for example: 
* R is turning the **R** face 90 degrees clockwise
* R' (pronounced "R prime") is turning the **R** face 90 degrees counter-clockwise
* R2 is turning the **R** face 180 degrees

## User stories
* **Turning a face**: Press the button with the face you want to turn and the direction you want to turn it (for any X2 move, press either X or X' twice)
* **Messing around and practicing**: From opening the app, or after pressing RESET, pressing any combination of face moves will let you play around with the cube and see how it works
* **Doing a timed solve**: Press SCRAMBLE and it will scramble the cube randomly (from the solved state) and the sequence of moves from the solved state to the scrambled state is shown, from there, any face turn will start the timer and your solve has begun. The timer will automatically stop once you solve the cube.
* **Go back to the solved cube**: Simply press RESET, even during a timed solve, and the cube will go back to being solved, and the timer will go back to 0.
* **Use my own real cube and time my solve**: Press ONLY TIMER and it will bring you to a screen with only a scramble, a timer, and a start/stop button.
You can scramble your own cube based on the given scramble and time yourself by pressing start when you begin, and stop when you finish. After pressing stop a new scramble will appear for your next solve. Press the back arrow to go back to the 2D cube.

## Architecture
The main java source code can be found at [this link,](https://github.com/taoaustin/SEG2105_A5-magic_cube_app/tree/master/app/src/main/java/com/example/magic_cube_app) and the XML files [here.](https://github.com/taoaustin/SEG2105_A5-magic_cube_app/tree/master/app/src/main/res/layout)

Here is a simple state diagram, and its respective umple code (files can also be found [here](https://github.com/taoaustin/SEG2105_A5-magic_cube_app/tree/master/umpleStateDiagram)):
![Oops something went wrong!](https://github.com/taoaustin/SEG2105_A5-magic_cube_app/blob/master/umpleStateDiagram/magic_cube_app_sm.JPG)
![Oops something went wrong!](https://github.com/taoaustin/SEG2105_A5-magic_cube_app/blob/master/umpleStateDiagram/magic_cube_app_sm_code.JPG)



## Testing
Considering this is a mostly visual app and also there is a random element associated, here are some manual test runs and the results:

============1===========

click RESET

click R R L' L' F F B B U U D D
(cube will have a checker-board pattern, timer will remain at zero)

click RESET (go back to a solved cube)

click SCRAMBLE
--My scramble was D2 L2 D' B L' R' B L D F R U L R2 U2 D2 L2 U' F D, an easy way to solve the cube is to do the scramble backwards, with turns reversed (U becomes U' etc., but U2 remains U2).

click D' F' U L2 D2 U2 R2 L' U' R' F' D' L' B' R L B' D L2 D2
(cube will be solved, I did it in 42 seconds, timer will stop)

click R R R R
(timer won't start again)

click SCRAMBLE

click R U R U R U R'

click RESET (timer was at 10 seconds)

(back to solved state, timer back at 0)

=========2===========

click RESET

click ONLY TIMER
(brings you to new screen, with timer, start/stop button, scramble string)

click START (START now becomes STOP)

wait 10 seconds

click STOP (STOP now becomes START, new scramble appears)

click START (timer goes back to 0 and etc.)

click back-arrow (goes back to 2D cube screen)