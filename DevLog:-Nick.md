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
**3D Studio R4**

1. With this software, in order to even view the object with a 3D perspective, a render is necessary. It would have been necessary to render very often, whereas in Maya, the editor itself is able to process a 3D perspective view, so constant renders are not needed just to view your object. I'd imagine you'd only render in Maya to see how the object looks with textures, light, animations, etc. Maybe in a few years we'll have software that can do even all that without a necessary render. 

2. 3DS4 and Maya have several similarities. For one, the view options (top, front, side, and perspective/user view), as well as many of the features like selecting vertices and moving, duplicating, jointing, or snapping them. It also has similar options for lighting, while of course Maya is much more in depth. I think the way in which modelers/animators think about a 3D space hasn't changed much from the time when 3DS4 was relevant to now, it is just the extreme software improvements allow that them to work much more quickly and efficiently.

3. This version of 3DS came out in 1994, along with Doom II, Donkey Kong Country, and Tekken. Also a shoutout to the Home Improvement game starring Tim Allen for SNES. Not 3D, but a classic. Great year for games. 

4. I think it would have been pretty cool to experience the dawn of 3D graphics, but I'm certainly grateful for the leaps in technology since then and I personally wouldn't have it any other way. Everything before this has led up to right now, so I don't wanna go back! You can't make me!  >:) 

# Week 4
**Midterm part 1, Oct 2**

**Which of Michael Brough's steps seem most important to you? why?**
I think treating the game you're making as a real game, even beyond the potential scope of what you are actually able to accomplish at the moment is important for fully realizing what you want/are able to do with the game and how you might implement all these things that make the game seem real and awesome to you. Of course, you must retain some level of reality and not scope a project to the moon and back, but fundamentally realizing the game as if it were real is important.  

**So... what is your midterm game concept?** (2-3 sentences maximum)
I want to make a game where you cook things. This is not drawing on any singular particular experience of mine, but I cook often and I enjoy it so it will be fun to make a video game referencing this. 

**What will happen in it? how big will your game world be? can you build all that?**
You will move around assembling ingredients, then prepare each ingredient probably just by smacking it against a table or something (i want to avoid the minigame/cooking mama format) and then mix all the ingredients together to make the food. Shockingly simply, but that's the same as cooking. 

**What will be hard to make? foresee any difficulties? what do you need to learn to do?**
I imagine it will be hard to model a lot of the assets. Beyond that, as far as the game is concerned, it may be difficult to discern when the player is "preparing" an ingredient since I don't want it to be automatic, but also not a separate mini game. It's going to take some time to strike a middle ground that I'm happy with. I initially thought that a lot of it would take place in Unity UI, so i'll have to become slightly more comfortable with that. 

# Week 5
**Midterm part 2, Oct 11**

In Kyle Pittman's article about devlogs, what resonated with me was the notion that I struggle with estimating and projecting how long a task will take. I always try to set deadlines and progress points for myself - especially when working on a project outside of school, that't the only way I can really persuade myself to get the work done. I'll often tell myself something like "by the end of the weekend, I'll have x, y, and z finished," and of course just doing this is very helpful. However I often do not realize the full scope of a particular facet of a project until I'm halfway through. In order to finish x, y, and z, I realize mid work session that it will also be necessary to do a, b, and c, before i can get to z, if that makes sense. More tasks pop up and the flow of work often gets cluttered. Keeping a devlog would be beneficial, but without a dedicated project manager or something i don't see this problem going away. I'm into it though. I like to see the work stack up, it makes it seem more real to me for some reason lol. 

Again, my midterm game is a cooking game where you gather together a bunch of ingredients, prepare them (chop them up), and add them to a cooking pot to yield food. This past week, I've completed the "chopping up" action and finalized/polished picking up and moving around items. These actions worked previously, but now they feel a lot better. I've also begun the 'mixing ingredients to make the food' part, which is working kind of / sometimes. Also, I modeled a cooking pot with a lid, and a knife, and assembled pretty much how the level should look, which is just one room (kitchen) with a counter, stove, and kitchen table. Of what I have left to do, I need to finish the mixing ingredients mechanic - I had it working before, but then i changed how i manage ingredients and it doesn't work as well. I know exactly what i need to do to accomplish this though, i'm not worried. I also need to make the game look decent: there are a bunch of Maya models i need, e.g. each food ingredient like a raw chicken and a couple different vegetables. These are not 'game critical' meaning of course they are important, but it does not matter what they look like (right now its still just cubes), so i'm not too excited about having to spend like two straight days in Maya making zucchini, but I'll get it done. I think my progress is pretty good. I'm not concerned about not finishing before the deadline - I'll definitely make it - but i do wish i had all the mechanics 100% done, but it never really works out that way. As I mentioned previously, managing tasks and time allocation is tricky, and at the forefront i thought there would only be 3 separate 'mechanics' i'd need to make, and at this point i realize there's like 5 or 6. Again, not a big deal, it's not THAT much work i have to do, so i feel pretty good about the project as a whole. Just wish I was a little better/faster at Maya.  


# Devlog 6
**Polycount 3D art, Oct 16**

Link to Original on Polycount.com:
https://polycount.com/discussion/187444/ue4-wip-alien-star-citizen-inspired-sci-fi-corridor

This artist (name Ryusaki) made a sci-fi spaceship corridor - a hallway decked out with machinery, computers, robotic arm looking things, and really excellent lighting. It honestly looks straight out of the new Doom (2016) which is to say it looks outstanding. Ryusaki says they were inspired by pretty much all things sci-fi since Alien and how they watched a documentation video on the making of Alien, which featured a lot of similar looking assets to the ones featured on this model. It seems like the majority of the asset was made in Blender, and is actually implemented in Unreal Engine 4 for lighting etc. It is a work in progress, but they creator mentions they have created 5 unique wall-segments out of 8 for the left side of the corridor so far, and they plan to create modular wall variations, which personally to me sounds so cool - modular level assets are always excellent and allow for a very cohesively and systematically designed level system that look and operate slightly differently, but undeniably feel part of the same family of asset. There are about 50 comments on this page, most of which read similar saying "it looks really good and the lighting looks really good," without much critique. The comments that do seem helpful though, are when the original artist posts a picture of something specific, like a pipe that would be connected to point 'x' in the wall, then people are able to comment useful feedback it seems like. For instance someone said the pipe seems out of place with the rest of the work and rather than being shiny should be more matte and dull/rusted, which makes sense. Looking at the entire work as a whole, it is difficult to ascertain what works and what doesn't when the whole thing looks pretty good, but when the work is broken up into smaller, distinct parts, it becomes easier to get to the bottom of what's holding it back.  

# Devlog 7
**10PRINT, Oct 23** 

1. Platform studies focuses on the lower computational levels of programming - the computer's core so to speak, including hardware alteration, operating systems, virtual machines, etc. Critial Code Studies (CCS) implements computer science theory and hermeneutics to yield a new outlook/interpretation of the code. CCS also focus on universal code, meaning the theory of code not tied to a particular language, and the implementations of algorithms in code. 

2. The "1" in "RND(1)" is the argument passed to the RND "method" so to speak. RND receives any positive integer as its argument (or parameter) which it uses to calculate a "random" number based on its algorithm. It is mentioned that RND(1) yields 0.185564016.

3. 10PRINT on run creates a 'maze' out of slashes/backslashes on the screen. The size of the maze/differing variables is dependent on the seed given as an argument, which again is the positive integer given to the RND() function. This 10PRINT function could be used in a game, probably mostly for aesthetic purposes, but it presents a feeling of old technology though the artwork. I could see it being used as a background perhaps or some similar aesthetic element for a game like VVVVVV whose art style matches this old hash computer layout. 

# Devlog 8
**10PRINT / esolang**

1. Of the 10PRINT ports listed, I like the look of the Unicode Perl port the best. Unlike some of the other ports, the Perl port is created in a similar fashion to the original 10PRINT since Perl's chr function is similar to the CHR$ in Basic. It chooses randomly between the two characters representing slash and backslash. The Perl port looks the best since the slashes are actually connected vertically and horizontally, as opposed to the other monospaced, unicode language methods. 
2. An esolang, or "esoteric language" in programming is made to test the boundaries of another programming language as proof of concept, to utilize and manipulate the output to produce art, or just to see what the language can do. I imagine the 10PRINT function, since it does fit this criteria of making computer/ascii art, it would be interesting to see how a procedural generated ascii field looks in some eso lang. 
3. I really like the idea of the Rockstar language, which basically is written so lines of code appear as song lyrics you might hear from an 80's rock group. A lot of it just comes down to just naming variables certain nouns, but the fact alone that this exists is very funny and interesting.  

# Devlog 9
**Prototypes**

1. Example 2 is a look-and-feel prototype made to test the user interface for manipulating the constraints on this chair object in a 3D environment. It as interactive and gave a good fundamental guide for how to interact with it, but the prototype did not explore the actual implementation of the product beyond its basic interactivity. 

2. Example 10 is also a look-and-feel prototype, this time consisting of a pizza box made used to represent the size, shape, and weight of a personal laptop computer. Treating the pizza box like the computer allowed them to observe how the laptop might be carried, how it is placed or stored, and what other objects are carried along with it considering it's size. This prototype is considered a success.  

3. For our final project, a video game clone, we will need to make a full integration prototype, as to say we will need to prototype all design aspects including its role, look and feel, and implementation. Let's get it.

# Devlog 10
**Final Project, 1**

So far, the project is going well for everyone I think. Me personally, I am helping to work on the Mario controller for Super Mario 64. There's a lot of mechanics within this system, so Andrew and I made a task list on Github and are slowly working through all the different actions Mario can do. I think we understand how each of them work, even if we havent implemented it yet, so that all seems good. We started merging our work together, and there weren't any problems, just some minor miscommunications on certain things. The prototype level we made was on a different scale from the character, so it will take a little bit of moving things around to fit all our systems together. For now, for a prototype level things are okay, but we'll have to revisit them later moving forward. 



# Devlog 14
** Final Project, 3**

A task i've recently completed was incorporating Mario's crouch+longjump and crouch+backflip into the game. In Mario 64, these two jumps (especially the long jump) are the most efficient and fastest ways to move around, which is why they are featured in every speed run, etc. I had an idea on how to start working on these features, and it did not take long to implement. However, once I implemented them, I realized that what i'd done would not be viable. I wanted to use AddForce to propel Mario on a specific trajectory, one for the long jump and another for the backflip, as to say that each time you perform the long jump, you will have exactly the same jump arc and distance covered, etc. I thought this would be similar enough to how it works in the real game, but it turns out having a dedicated jump arc is very detrimental to a platformer such as Mario 64, so this whole process of me making these functions needed to be scrapped. 
What I ended up doing instead was to more simply manipulate the jump height and In-Air control speed when you perform the longjump or backflip (with different values for each, of course), which feels a little clunky at the moment, but it is a much more useful tool than the previous iteration of these jump functions. A lot of the problem was that my ideas i had for implementing these features may have worked on their own, but what ended up happening is that they contradicted a lot of the other features we had already implemented. For instance, the normal jump interfered with determining when a long jump should occur. Also, just the way we first implemented basic movement ended up getting in the way of the long jump code. While working on these features, I had to do a lot of backtracking through features that previously were considered done and perfect (or at least adequate), and what ended up happening is some of these completed features ended up breaking when I necessarily changed them slightly. 
Of course it would have been optimal to have mapped out precisely how we planned to implement each feature before we even started coding - it would have helped avoid a lot of this backtracking and headache. 