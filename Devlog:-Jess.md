## Devlog_04
HOW TO DO A GAME JAM

Which steps are the most important, and which are you going to ignore?
* I think the steps that are most important are conceptualizing the idea of your game, actually making it into a game, and definitely playtesting it a lot (also get others to playtest it and give feedback) so that it can feel as real and good as possible.
* Hopefully I'll be able to ignore step 9 (throwing away the game and starting over). The goal is to make a coherent enough game that I will never get to that point! :)

Keeping steps 1-3 in mind, what's your midterm project idea and work plan?
* I used to have a cat back when I lived in Malaysia and Singapore that we had to give up for adoption when I graduated high school. He was a foster cat, whose parents were initially stray cats, and so he really liked to spend time outside (and occasionally fight with random stray cats to assert his dominance or something). One time, he left and didn't come back for a few months. My mum and I were so worried, and almost gave up on hope of finding him or having him back. So for my autobiographical game, the player will be searching for my cat: putting out food/water bowls, leaving the door open, searching around the apartment complex for clues, etc. I hope to make it a sentimental and emotional game, that has a happy ending (finding the cat again!).
* I'm going to start by making a list/plan of what I need, and what additions would be nice if I have extra time, to make the game. And since this is more of a narrative game, it's really important for me to map out the layout of the game, and determine where the player can go and what they can do (finalize storyline). Then, as step 3 stays, I'll start with the most basic player controls (moving, looking, maybe small interactions with food bowls, etc.) and making some models in Maya, and then the rest of the game! :)


## Devlog_03
MESSEING AROUND IN 3D STUDIO R4

Why do you think the user makes renders at 2:22 and 3:18? Why do you think we don't regularly make renders when working in Maya today?
* So that they can actually see what the object would look like in game, instead of just the white lines that they see as they are modeling.
* Because the models we make in Maya already look like how they will be seen in game (or at least very similar).

Which functions/buttons from 3DS 4 are in Maya too?
* Surface modeling buttons by face/object
* Buttons to make objects (box, sphere, cone, vertex, etc.)
* Modifying buttons to model/move objects (scale, move, rotate, etc.)

What year is 3DS 4 from? Google/name two 3D games from that year.
* 1994, Tekken, SimCity 2000

Do you wish you were alive making 3D back then, or are you thankful you are learning 3D in 2018?
* definitely very thankful to be learning 3D now!


## Devlog_02
3D GRAPHICS: CRASH COURSE CS #27

Why do we rely on triangles instead of quads (squares) in 3D graphics?
* Polygons are used to create complex shapes and meshes, but meshes can get very dense and complicated. When they're too dense, they can actually slow down the frame rate of your computer. As such, triangles are used because they are a simpler shape than quads.  They have three points, which allows you to draw a plane through the triangle in a 3D space.

  (Never use N-Gons because we don't know how they're going to triangulate!!)

What's the difference between Painter's Algorithm vs Z-Buffer?
* The Painter's Algorithm is when you render things furthest away first, just like how a painter starts painting the background first before the middle and foreground.
* Z-Buffering achieves the same output as Painter's Algorithm but through a different method. It keeps track of the closest difference to a polygon for every pixel in the scene. It maintains a Z-Buffer, which is the matrix of values for every pixel in the scene. First, it initializes every pixel to a value of infinity, then checks the distance of the polygon versus what's in it's z-buffer. If the polygon is in front, then it's coloured. Otherwise, it stays the same. 

  (Occlusion = blocking/visibility)
  (Z-Buffering is more efficient than Painter's Algorithm because it only renders what's necessary aka what can be seen.)
  (Z-Buffering also called Depth Buffer)

Look at a physical surface near you. What is its surface normal in Vector3? Why?
* The direction a polygon faces is called the surface normal; the direction is perpendicular to the polygon's surface. 
* The surface normal of my mousepad would be directly up. It's a rectangular piece of metal lying flat on my desk; the direction it points would be on the Y-axis.

Pick a part of the video where you thought either "wow that makes so much sense" or "wtf is that, why would you do that?"
* To me, anti-aliasing was the most intriguing part of the video, and the part that made the most sense. It's interesting to think how much people like to have smooth edges. Even text has anti-aliasing! You would think that simple lines or text would be more rigid, but they have also been smoothed out for the pleasure of our eyes. That's definitely something I will keep in mind when going forward in design and art.

***


## Devlog_01
THE DOOR PROBLEM

Which industry role(s) sound the best and/or worst to you?
* I would say that the concept artist or character artist roles are the best and most suitable for me, as I've always wanted to have a career making art for games or other entertainment. I'm most experienced in illustrations and drawings, so I would definitely be the most comfortable in those particular artist roles. I would love to try learning animation though, as I'm not sure if I would like it better or not. 
* I think the worst role for me would be any of the programmer roles. While I can code and do have experience in programming, it's not really something that I'm particularly interested in or can imagine myself doing everyday for an extended period of time (much less my entire life).

Which role(s) was surprising, boring, easy, hard, cheap, expensive, or ____?
* I was surprised at how easy England makes the CEO role seem. I'm not really sure exactly what a CEO of a game company does, but my dad as a CEO for a tech/business company is constantly working and always doing so much for his company, so I think she may have oversimplified it.
* One of the roles I think seems really difficult is the localization role. I've done translation work as an intern before, and it's already very difficult to just translate very straightforward and serious documents, so I can't imagine how difficult it must be to translate dialogue to capture the same kind of mood and emotion across different languages.