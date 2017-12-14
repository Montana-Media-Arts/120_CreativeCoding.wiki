# HW 5 | Animation, Variables, & Simple Math

Using the `draw()` function, create a sketch that changes over time! This sketch can take one of two directions;

1. You can create a character of some sort (similar to last week) that moves
2. You can create an abstract image that changes over time.

Remember, the key to creating a dynamic sketch is to have function arguments that change overtime, between subsequent iterations of the `draw()` loop.

## Specs:

This sketch should include (all of these):

- Obvious change over time (animation).
    - This means that the "meat" of your work will be in the `draw()` function.
    - You will need to use the `setup()` function to "setup" your sketch. This includes;
        - `createCanvas()`
- Your sketch should leverage variables to store data, alter data, and pass data around.
    - Remember, you use the `var` keyword to define a variable _symbolic name_.
    - Remember, variable naming conventions and style guides.
        - [w3schools variable tutorial](https://www.w3schools.com/js/js_variables.asp)
        - [multi-word conventions](http://javascript.info/draft/variable-naming)
    - Pay attention to "scope".
        - i.e. where you define a variable and how it is used.
        - Remember, variables defined outside of `setup()` and `draw()` are available _globally_.
        - Variables defined in scope and draw are only available to the function they are in.
        - Variables defined inside `draw()` will be reset every loop.
            - i.e. The following will result in the value `2` every time;
            ```javascript
            draw(){
                var incrementingNumber = 1;
                incrementingNumber = incrementingNumber + 1;
            }
            ```
- Your sketch should include, 1 element that changes over time, independently of the mouse (i.e. use variable math).
- Your sketch should include, 1 element controlled by the mouse.
    - `mouseX`
    - `mouseY`
- Your sketch should include, 1 element that is in relation to the canvas size.
    - You will need to use the `width` and/or `height` environment variables to do this.
- Your sketch should also follow the style, naming, and readability guidelines presented this week.

You should also continue to use the skills, functions, and techniques presented in the previous week. This will be necessary to complete the assignment (but you will not be graded for the inclusion).

As always, include lots of comments about what each section, _does_, or is _trying to do_.



# SUBMISSIONS

_NOTE: Please remember to include your section number after your name with your submission. You should also include links for your hw-5/ repo directory and the live "Portrait" sketch._

- Michael Musick, 50 - [Live "Portrait" Sketch](https://montana-media-arts.github.io/120_CreativeCoding_Fall2017/hwExamples/HW-5/) - [hw-5 readme](https://github.com/Montana-Media-Arts/120_CreativeCoding_Fall2017/tree/master/hwExamples/HW-5)

- Jon Swallow, 51 - [Live "Animation" Sketch](https://jonswallow.github.io/120-work/hw-5/) - [hw-5 readme](https://github.com/JonSwallow/120-work/tree/master/hw-5)
- Tanner Dodd, 50 - [Live "Animation" Sketch](https://tannerite00.github.io/120-work/Hw-5/) - [Hw-5 readme](https://github.com/Tannerite00/120-work/tree/master/Hw-5)
- Jackelyn Stob, 51 - [Live "Animation" Sketch](https://jackelynstob.github.io/CreativeCoding1/hw-5/) - [Hw-5 readme](https://github.com/jackelynstob/CreativeCoding1/tree/master/hw-5)
- Toby Long, 50 - [Live "Animation" Sketch](https://stuffnthingz.github.io/120-work/hw-5/) - [Hw-5 readme](https://github.com/StuffnThingz/120-work/tree/master/hw-5)
- Hans Sommerhoff, 50 - [Live "Animation" Sketch](https://hansolo43.github.io/120-work/hw-5/) - [hw-5 readme](https://github.com/HansOlo43/120-work/tree/master/hw-5)
- Zach Hockenberry, 50 - [Live "Animation" Sketch](file:///C:/Users/Zacha/OneDrive/Documents/120-work/HW-5/index.html) - [hw-5 readme](https://github.com/Zachberry777/120-work/tree/master/HW-5)
- Dominik Stallings, 50 - [Live "Animation" Sketch](https://dominikstallings.github.io/120-work/hw-5/) - [hw-5readme](https://github.com/dominikstallings/120-work/tree/master/hw-5)
- Benjamin Agosto, 51 - [Live "Animation" Sketch](https://Benji0130.github.io/120-Work/hw-5)
[hw-5 readme](https://github.com/Benji0130/120-Work/tree/master/hw-5)
- Madison Flaget, 51 [Live Sketch](https://madisonflaget.github.io/120-work/hw-5/) - [hw-5 Readme](https://github.com/madisonflaget/120-work/tree/master/hw-5)
- Trason Provence, 51 [Live "Animation" Sketch](https://trason-provence.github.io/120-work/hw-5) - [hw-5 readme](https://github.com/trason-provence/120-work/tree/master/hw-5)
- Allen Harguess, 50 [Live "Animation" Sketch](https://allenharguess701.github.io/120-work/hw-5/) - [hw-5 readme](https://github.com/allenharguess701/120-work/tree/master/hw-5)
- Mike Stevens, 51 [Live "Animation" Sketch](https://mikestevens1161.github.io/120-work/hw-5/) - [hw-5 readme](https://github.com/MikeStevens1161/120-work/tree/master/hw-5)
- Katy Spence, 50 [Live "Animation" Sketch](https://katyspence.github.io/120-work/hw-5/) - [hw-5 readme](https://github.com/katyspence/120-work/tree/master/hw-5)
- Rachel Holton, 51 [hw-5 readme](https://github.com/rachel-holton-burnett/120-work/tree/master/hw-5) [Animated Drawing](https://rachel-holton-burnett.github.io/120-work/hw-5/)
- Jacob Williams, 50 [Live "Animation Sketch](https://jaketheflare.github.io/120-work/hw-5/) - [hw-5 readme](https://github.com/JakeTheFlare/120-work/tree/master/hw-5)
- Daniel Cook, 51 [Live "Animation Sketch](https://danandcook.github.io/120-work/hw-5/) - [hw-5 readme](https://github.com/danandcook/120-work/tree/master/hw-5)
- Michael Johnson, 50 [Live "Animation Sketch](https://mjohnson92.github.io/120-work/hw-5/) - [hw-5 readme](https://github.com/mjohnson92/120-work/tree/master/hw-5)
- Kaitlin Clifford, 50 - [Live "Animation" Sketch](https://kaitlinclifford.github.io/120-work/hw-5/) - [hw-5 readme](https://github.com/kaitlinclifford/120-work/tree/master/hw-5)
- Leah Becker, 51 [Live "Animation" sketch](https://lbecker137.github.io/120-work/hw-5/) - [hw-5 readme](https://github.com/lbecker137/120-work/blob/master/hw-5/read-me.md)
- Marc Lenahan, 50 - [Live "Animation" Sketch](https://marclenahan.github.io/120-work/hw-5/) - [hw-5 readme](https://github.com/MarcLenahan/120-work/tree/master/hw-5)
- Manuela Cardenas de la Miyar, 50 - [Live "Animation" Sketch](https://dmecam.github.io/120-work/hw-5/) - [hw-5 readme](https://github.com/DMecam/120-work/tree/master/hw-5)
- Galen Koon, 50 - [Live "Animation" Sketch"](https://galen-koon.github.io/120-Work/hw-5/) - [hw-5 readme](https://github.com/galen-koon/120-Work/tree/master/hw-5)
- Dominic Rosatti, 51 - [Live "Animation" Sketch"](https://domtsvg.github.io/120-work/hw-5/) - [hw-5 readme](https://github.com/DomTSVG/120-work/blob/master/hw-5/readme.md)
- Eric Wilsey, 51 - [Live "Animation" Sketch"](https://ewilsey.github.io/120-work/hw-5/) - [hw-5 readme](https://github.com/ewilsey/120-work/blob/master/hw-5/readme.md)
- Jack Lawless, 51 - [Live "Animation" Sketch](https://lawlessofcourse.github.io/120-work/hw-5/) - [hw-5 readme](https://github.com/lawlessofcourse/120-work/tree/master/hw-5)
- Rachel Agosto, 51 - [Live "Animation" Sketch](http://rachelagosto.github.io/120-work/HW-5/) - [HW-5 readme](https://github.com/RachelAgosto/120-work/tree/master/HW-5)
- Thomas Clark, 50 - [live "Animation" sketch](https://tclark1178.github.io/120-work/Hw-5/) - [HW-5 readme](https://github.com/tclark1178/120-work/tree/master/Hw-5)
- Meghan Goodpasture, 51 - [Live Animation Sketch](https://meghangp.github.io/120-work/hw-5/) - [HW-5 readme](https://github.com/MeghanGp/120-work/tree/master/hw-5)
- Shelby Swanson, 50 - [Live Animation](https://shelbsjean.github.io/120-works/HW-5/) - [HW-5 readme](https://github.com/shelbsjean/120-works/tree/master/HW-5) 
- Levi Goddard, 50 - [Live Animation](https://levigoddard.github.io/120-work/hw-5/) - [HW-5 readme](https://github.com/levigoddard/120-work/blob/master/hw-5/readme.md)
- Rachel Bietry, 51 - [Live "Animation" Sketch](https://rbietry.github.io/120-work/hw-5/) - [hw-5 readme](https://github.com/rbietry/120-work/tree/master/hw-5)
- Cory Paringer, 51 - [Live "Animation" Sketch](https://corypari.github.io/120-work/hw-5/) - [HW-5 readme](https://github.com/corypari/120-work/tree/master/hw-5)

#### Late Submissions

- Daine Gostas, 50 [HW-5 readme](https://github.com/Daine-Gostas/120-work/tree/master/HW-5) - [Live "Animation" Sketch](https://daine-gostas.github.io/120-work/HW-5/)
- Jerri Royland, 50 [hw-5 readme](https://github.com/jerrifaye/120-work/tree/master/hw-5) - [Live "Animation" Sketch](https://jerrifaye.github.io/120-work/hw-5/)
- Lauren Godwin, 50 [Live "Animation" Sketch](https://laurengodwin.github.io/120-work/hw-5/) - [Hw-5 Readme](https://github.com/laurengodwin/120-work/tree/master/hw-5)
- Breyer Hill, 51 - [HW-5 readme](https://github.com/breyerhill/120-work/tree/master/hw-5) [live "animation" Sketch](https://breyerhill.github.io/120-work/hw-5)