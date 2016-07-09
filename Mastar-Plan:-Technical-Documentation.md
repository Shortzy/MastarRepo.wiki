
Mastar Plan: Technical Documentation
                                _7/9/2016_

**Abstract**

In this documentation, every aspect of the development process of MP1 will be covered in full detail. 
Game system, Game Design and Game Play discussed in meetings will be explained thoroughly. Code and Algorithms used will be explained step by step. Reference to the source code are available on GitHub.

_MP1 =  Current Project._                               _TBD = To Be Discussed_ 

**June 2016:**

 The team gathered in the Mastar Office 5 days per week to work on MP1. Game Design and development were the main focus of this month. 

_Game Design:_

The whole scope is still in development. It is concluded that:

**_1- The game has Play Mode and Design mode:_**

Play Mode: The player drives a _vehicle_, dodges obstacles and  does the required to get to the finish line.

Design Mode: The player uses his finger, and given tools to design his very own map.

**_2- Play Mode Details:_**

a) There can exist different types of vehicles ( Cars, Motorcycles..etc).

b) While driving, there exists a special button. It can be universal for all vehicles or each vehicle can have its own special button. (TBD)

c) Game Play is inclined to an arcade type of game play (e.g. Rocket League). Vehicle control is relatively easy.

d) Aerial Controls: 3D rotation mid air.

**_3- Design Mode Details:_**

a) The Player can use his finger to draw a line from the starting position to the ending position, This line is translated to be the track.

b) Each track consists of a set of scenes, put together to form the whole track. (TBD).

c) Players can navigate between scenes using a button(<- ->)/function(swipe right/left).

d) Each scene consists of 2 view: Side View and Top View.

e) Side View deals with the track shape in the vertical y-axis (going up/down). For example, a straight line in means there are no curves.

f) Top View deals with the track shape in the horizontal x-axis (going left/right). For example, a straight line means there are no turns.
                  
g) Each scene has a default start and end point that must be connected (TBD).
                     
h) Each inch represented in Side View has its Top View component, so both views complete each other.
                     
i) Erase Button and Whole Map Button (Combines all scenes and views the whole map).
                     
j) Fit button: Understands designer when drawing straight lines and curves (TBD'').
                     
k) Add Scene Button.
                     
l) When editing one view of a scene, the other scene appears as a small window on the top left. This scene gets highlighted continuously along the progress of the scene being edited. This is to show the designer both dimensions of the inch being edited.
                     
**_4- Scale of the track must enlarged and correctly implemented (TBD)._**

**_5- Many to One functions: Loops and curves (TBD)._**

**_6- Tool Box:_** 

a) Straight Line Tool


b) Zoom


c) Pen


d) Snap Feature


e) Nodes for Snap

**_Game Development:_**


In order to implement the elements discussed in Game Design, two teams were formed: R&T (Rasm & Targama) and L&D (Laf & Dawaran).

**R&T:**  This team is focused on implementing design mode. 

_Rasm:_ This is the part where the player fills the scenes in order to draw tracks. 
The initial challenge was to display some drawing on the screen. The team initially proposed using the brush. This is to change the color of every pixel recorded by the screen to the color of the line to be drawn. This is to trick the player into thinking s/he is drawing a line, but in reality we’re just playing with colors. The problem with this technique is that the line appears as a dotted line. This is because, when we swipe relatively fast, the screen does not record every single pixel swiped. If you draw slowly, it would be better, but very inconvenient. Instead, we used the trail renderer component. It’s the same idea, but the main difference is that Unity made this component fill gaps between recorded input coordinates. It does so accurately, but if we draw a curve, relatively fast, there may appear some pointy edges which should not be there. This is a challenge to be tackled. 

_Targama:_ This is the part where the whole track gets translated into a real world object, or in our case a mesh. A mesh consists of a set of vertices which form triangles. Gathering these triangles forms our object. Any Object is a mesh, for example, a cube. From the mesh, we can make a collider and set a material. This the fundamental basis of Targama. From the recorded vertices during Rasm, we connect the dots with triangles, complete the triangles to make rectangles. Rectangles, connected with each other along the drawn path, form the whole scene.






**L&D:** This team is focused on implementing play mode.

Play mode includes primarily the vehicle driven. Using the Car Model from the Unity3D Standard Assets file, the team will work on understanding, revising and using the content of that model and its scripts to customize it in order to fit the required specifications of our game. Car controls include camera controls, drifting, speed and brake control, as well as a special button (for trial, TBD). 


**_Production:_**

Mastar Plan Working Hours: Starting July 14th: TBD

Teams:

R&T:  Amr & Azzazy & Mark(TBD)

L&D: Ali & Mazen & Samy(TBD)

Vehicle Modeling: Marwan


