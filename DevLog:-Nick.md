# Week 1

**Homework 1 - The Door Problem:**
The industry role that sounds the best to me is Combat Designer, as well as UX Engineer; which is funny since those are two very different jobs. Combat design would be the most fun for me to do, and it holds the most significant bearing towards the actual gameplay, as I see it. The work of a UX Designer, however, goes mostly unnoticed by the player, but nevertheless it is one of the most important roles since they are coming up with and testing the fundamental reasons why certain elements should be in the game. As to say they determine what aspects of the user's experience actually have purpose vs. what is just for show or additive flair, and that really resonates with me. 

I was surprised to find so many different "artist" roles. Obviously there are differences between something like environmental artist vs. character artist, but I was surprised to find so many more by way of concept artist, FX artist, etc. In my mind, unless you're working with a Massive AAA game studio, there was just the general "artist" roles who takes care of all of that. Similarly this applies to sound design/engineering. It was also interesting to see the depiction of the executive roles like CEO and creative director: I feel as though these roles were depicted as not entailing much work at all. The truth is i have no clue how much work or significance the executive roles have, but they are certainly important and it was interesting to see how they are depicted in this problem. 

# Week 2
**3D Graphics** 

1. Why do we rely on triangles instead of quads (squares) in 3D graphics?_
  - We use Triangles over other shapes for simplicity. Only three points are necessary to determine a plane in 3D space, and of course a triangle is made of only three points. Using shapes with more points would be unnecessary and would hence slow down the game/animation/3D rendering.

2. What’s the difference between Painter’s Algorithm vs Z-Buffer?
  - Painter's Algorithm and Z-Buffering are two different methods of 3D rendering. The Painter's Algorithm sorts all polygons in the scene from farthest to nearest, then renders them in that order. Z-Buffering does not sort the polygons, but instead keeps track of each polygon's position on the Z-Axis. It then draws each pixel on the screen accordingly having already determined which are covered by other polygons, and if they are covered they do not need to be drawn at this time.

3. Look at a physical surface near you. What is it? If it were in a video game, what is its surface normal in Vector3? Why?
  - The surface normal is the direction a particular polygon is facing - so it is the direction perpendicular to the shape's surface. I am working on a wooden table; the upper surface of the table is parallel to the ground. In a 3D rendering, the table's surface normal would point upward along the Y-axis. 

4. Pick a part of the video where you thought either "wow that makes so much sense" or "wtf is that, why would you do that?"
  - In general, I was surprised how many different algorithms exist for determining a plane's location in 3D space. Obviously some methods are more efficient than others, so why would you ever use the others? I imagine these algorithms were determined at different periods of time where at the time they were the most efficient or the only method that hardware can handle. Or they might each be optimized for specific types of projects. Would the same game ever use multiple algorithms for different sections of the game / different shapes or types of objects? Or would they only use the one? Each algorithm makes sense on its own regarding how it works, but when should each one be used vs. another?

# Week 3
** 3D Studio R4 **

1. jahdka