Hiya!
### The Door Problem
* Which industry role(s) sound the best and/or worst to you?

Out of all the industry roles to pick from I'm pretty conflicted, I'd hate to give up making art just to write code.  Why does one have to come at the expense of others? I've always been unable to decide what I've wanted to do because I absolutely making games by myself, I'm a control freak. I think I've grown out of it that I'm not terrified of handing over development to other people now but I still like doing everything on a project. But out of everything probably code, it's fun and solving something makes me feel great about myself!  I don't even need therapy for my daddy issues, solving a syntax error will set me on a high I'll ride out for weeks!  The worst job I can think of is being a CEO, to never work a day in your life while brutally extracting profit from the hands of the workers while you sit in your castle far away as the common folk starve and stand oblivious to the growing sentiment of camaraderie that the peasant class will finally break the chains to storm and dismantle the state... and we're no longer talking about game design.
* Which role(s) was surprising, boring, easy, hard, cheap, expensive, or ____?

There's probably not a single job in the game development industry that I'd call easy (except for the CEO), but for most of my life I though game "design" wasn't something that was important.  I never realized how much time and effort went into making sure that every mechanic properly worked with each other to create a cohesive experience.  I always thought that I could just circumvent actually trying to design games by copying from other people. But then I ended up convincing myself that my platformer game required a stamina bar from dark souls.  Good design is a must.

### 3D Graphics
* Why do we rely on triangles instead of quads (squares) in 3D graphics?

Because drawing polygons with more and more vertices is taxing on computers we want our basic unit of polygon rendering to take up as little space as possible. A polygon made up of three points has the lowest amount of points to still be considered a polygon and is an ideal candidate to use for 3D objects.

* What’s the difference between Painter’s Algorithm vs Z-Buffer?

The painter’s algorithm arranges all the 3D objects in a scene from their distance from the screen and draws each object from the farthest to the closest. The Z buffering technique creates a matrix of values for the screen that checks the distance for each object, going through each objects and determining if it will draw the pixels from that object if it has a closer distance to the screen by checking with the matrix.

* Look at a physical surface near you. What is it? If it were in a video game, what is its surface normal in Vector3? Why?

I’m currently next to a sink underneath a bunch of lights. Because the object’s surface is directly facing a light source, in a 3D game it’s surface normal would be incredibly light because it reflects the light shining on it.

* Pick a part of the video where you thought either "wow that makes so much sense" or "wtf is that, why would you do that?"

I didn’t realize that Z buffering would actually save time but now that I think about it, using a matrix and not going through a series of objects to list them from farthest to closest actually does save time. Although I don’t really care about efficiency because it’s never been a problem for me but I’m still really impressed people figured out how to do that!

### Messing Around in 3D Studio
* Why do you think the user make renders at 2:22 and 3:18? Why do you think we don’t regularly make renders when working in Maya today?

Because 3D studio was very limited and hardware wasn't powerful enough, the user could only see the object they were creating from a few angles.  In order to know how the final object would look like they would need to render the object to be sure how it would look in the scene.  Nowadays 3D programs like Maya can show objects being created with their tools from multiple different angles which means the user doesn't have to render the image to accurately see what it will look like.

* Which functions / buttons from 3DS 4 are in Maya too? Name at least 3 similarities.

Creating primitives, rotate, move, scale, how the vertices are individually moved.

* What year is 3DS 4 from? Google / name two 3D games from that year.

It's from 1994, Donkey Kong Country and Doom 2 came out that same year.

* Do you wish you were alive making 3D back then, or are you thankful you are learning 3D in 2018?

Why would anyone wish something so cruel on themselves? Heck yeah I'm thankful ;^;

### Game Jam Reading
*which of Michael Brough's steps seem most important to you? why?

I like trying to conceptualize a game first and then creating the game from a schematic for something that technically doesn't exist.  I think it helps with the process because it allows for you to not focus on minute design issues and instead asks how the mechanics could come together.

*so... what is your midterm game concept? (2-3 sentences maximum)

A game about sailing and funerals. You sail across Santa Barbra's coast and spread the ashes of a deceased family member while reflecting on it.

*what will happen in it? how big will your game world be? can you build all that?

You can talk to a few family members, but it really is about feeling lonely and lost.  The game seems big because of the ocean but it really is small in scope.  After finishing the ocean, I just need to make a boat and the dialogue systems.

*what will be hard to make? foresee any difficulties? what do you need to learn to do?

Because it's meant for my grandma I want it to be as hard as a walking sim, so not really hard at all.  It's more about choosing the right dialogue to talk to the family members.

### 3D Modeling Thread
https://polycount.com/discussion/200434/wip-3d-elesett

I really loved the 3D modeling process behind this one because every time they changed their rendering technique it completely changed how you looked at the model.  They were going for a very intricate dark souls inspired design with the armor which was based off several references to ornate french armors.  They changed how it was designed after they went back and shaped the armors to be more orthogonal and round.  The big part that I loved was how they remade the mosquitoes.  SO much of the model changes when they added the texture, what I originally thought was copper immediately became thick hide with the inclusion of molted insect flesh art.

### Esolangs & Ports
I liked the Apple 2 port because the lines look curved and it has a very nice type face that brings out the shape of the maze.  The gradient effect and dithering is great.  In order to port 10print to the pc, the characters had to be changed because the character indexes needed to like walls, explaining why there are curved lines in the program.

An esoteric language is a language meant to challenge what programming has to look like.  They're fringe experiments into how code is structured and sometimes start off as inside jokes but then grow into small subcultures.  Brainf#ck has an interesting way of conveying minimalism through abstract code syntax that makes it impossible to read.  While not designed to be widely use, they're important to how code evolves and getting us to be appreciative of the languages meant foe wised spread

I definitely love ArnoldC, I don't really know that much about terminator and I never really knew that much abut Arnold Schwarzenegger, but I absolutely love the novelty of watching people groan when I tell them I made anything in ArnoldC.

### What Do Prototypes Prototype?
* what type of prototype is example 2, and why?

This prototype is made for art passing and getting the general feel of how the user will visually engage with the prototype.

* what type of prototype is example 10, and why?

This prototype is more developed version of example 2 that incorporates a concrete physical design that tries to execute on the ideas presented by earlier prototypes.

* what kind of prototype are you making for the final project, and why?

I'm going to make a prototype that puts together user feel and sketches out how the user will experience the game, except with capsules and box colliders.

### Reflect On Your Project
I'm feeling pretty good about the project since we managed to finish all the inventory systems except for removing items, checking their storage, and checking the items themselves.  The player can now reload and can add objects to their inventory.  The player can also heal and combine objects.  The only problem is that when creating the checking system that requires 3D objects to be seen in the UI overlay which I don't know how to do yet.  So far we've decided that checking items isn't really important and we should instead focus on creating several levels, finishing the Jill model, and finishing the combat and AI mechanics.  But I feel pretty good about where we are on our project that I might take a break sometime soon.

### Project Check In
* how did code review go? did you learn / realize anything about any part of your project, or workflow?

Code review went pretty well, I learned about Enums and making code functions for other people.  I realized I made a function for setting items based on a Minecraft mod’s conventions of assigning a number to each item and using that number to index items in an inventory. I never realized how archaic it might be to search for those items on a regular basis or how hard it was to memorize item values for the sake of making a game. I had to remember “9” is the index for Gun Clips.  That’s a lot of work.

* talk about one thing you are doing well

We’re making good progress. The game is coming together albeit at a slow pace. I’m having with all the stuff being done and our ability to get work done within a small amount of time.

* talk about one thing you need to improve; how are you going to improve at it?

Communication, and I have to definitely work at it. Sometimes I feel like I’m treating this project like a solo project just because I’m used to that and I know it’s bad.  I feel bad sometimes because deep down I feel it’s because showing that I need help is a weakness but it’s not. I don’t know why I keep putting pressure on myself to do tasks for other people but it’s only because I’m afraid I’ll be letting other people down if I’m not there to do something that’ll break the project for someone else. I really should take a break but I compulsively refuse to let myself perform some self care.  I think I’m going to try to focus less on coding and work on some art because it’ll be relaxing and also stop me from preventing my team from working on code.

### Project Check In Part 2
* emotionally, how do you feel about the project right now? are you depressed? worried? optimistic? excited?... and why do you feel that way?

I think the project is going pretty well but I'm kinda worried because I couldn't work that much on the project because I was gone.  I had a hard time communicating and I was kept up with a ton of work at home.  But I have big hopes for what we can get done in the next two weeks!

* talk about one specific problem that happened with the project, and how the group fixed it
There was a problem with enemy spawning and doors not aligning so I had to explain how door id's work.  I have a system where the doors in the game search for other doors to move the player to in a specific instance of the game and it didn't work because the doors kept searching for doors in the wrong rooms.  Luckily its fixed now and I might now have to worry about it.  Maybe?

### Devlog 14
* talk about one task you completed, and how long it took -- it probably took longer than you predicted... why? was anything surprisingly difficult or tricky?

I made the textures this week, it actually took a really long time.  I made the textures through Asprite to make them as pixilated as the original game.  It was pretty hard because I'm not that much of an art oriented person and I also had to make sure the art properly looped over and was seemless through the asset.

* talk about a mistake you made or a misunderstanding you had about the project... when did you realize it, and how did you resolve it?

I thought that the zombie 3D model wasn't done when it turned out it was.  Now that I cleared that up with McKenna we're good to go.
