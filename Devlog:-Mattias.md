Mattias' Devlog

### The Door Problem ###
Out of all the roles England talks about, I think the jobs of the Environment Artist, Gameplay Programmer, Lighter, Network Programmer, and Art Director sound the best or most fun. Most of these roles share the trait of being hands-on; the employee actually gets to create something. Art Director sounds cool because you get to realize a specific vision and don't have to do all that much time-consuming work.
I think that PR, Monetization Design, Project Manager, Producer, and Publisher sound like some of the least fun jobs to me. They all seem relatively abstracted from that actual production of the game (yet they probably get paid more...) and are concerned a lot with logistics, money-making, etc. All of these things are definitely crucial, but definitely not up my alley.

Out of all of the roles, the CEO sounds by far the easiest. Granted, I'm sure they have to make super "big" decisions for the company and have to make the share-holders "happy" all the time, their actual day-to-day labor seems minimal.
Being a concept artist sounds really tough, as one must create multiple detailed iterations/versions of a door, knowing that only one of them (hopefully) will get chosen. The role of a system's designer also sounds pretty tough, as you constantly have to weigh things against everything else in the game. "What's the xp gain of a door opening in comparison to beating a boss, discovering a new area, making a friend, etc."

### Intro to Computer Graphics ###

Triangles are Used instead of Quad's (or other shapes) due to their simplicity. It is just enough points to be able to
draw a plane through it. Additionally, it allows for more detailed shapes, due to having less vertices.

Z-buffering is a more computer science-y way to handle depth in graphics. Painter's algorithm starts by sorting the polygons by furthest-to-nearest, whereas z-buffering stores distance values in each pixel, and only z-value pixels lower than the current set value are painted. Using this, you often get to skip painting certian pixels.

The normal Vector of the top of my desk would be (0, 1, 0) ... I think,

When she talked about anti-aliasing, it was definitely a big "AHA" moment for me. It's super clever and explains so much
about 2d textures, fonts, etc.

### Old School 3D Software ###

I think the user makes multiple renders because maybe there isn't the luxury of switching between un-rendered and rendered views so they are saving a copy of a render they know they're okay with before they keep moving forward.

There are a bunch of similarities between 3ds and Maya. Notably, the usage of different camera angles like perspective, top, side, and front. Additionally, you have the option to place and move vertices. Like 3DS, Maya also has an auto-smooth function.

This version came out in 1994, along with Doom 2 and Bungie's Marathon, one of the first FPS for mac.

I think it would have been cool to have kind of grown up with the early progression of 3d computer graphics, but the power of maya (and a lot of other things) make me quite happy to be alive and doing 3D modeling in 2018.

### 10 Things I Learned ###

Of all of the things written about in this blog post, what resonates the most is that estimating the amount of time things will take is extremely difficult. For example, this past week, I thought that modeling the interior of this game space would be a breeze and only take a few hours, yet its proven to take WAY longer than that. I'm finally at a place where I can start UV'ing, but even that is taking way longer than I thought. I hope that with more experience, setting realistic deadlines will be possible.

Last week, I focused mainly on modeling the space, and figuring out things with the UI and general movement around the space. I have the greybox of the space completed, and I feel like if I place all of the bros in the space evenly, the space will complement the gameplay well. I'm having trouble figuring out the best way to indicate to the player that some of the bro's are going on a rampage, and need to decide on that pretty soon. This next week, I want to finish UV'ing and texturing the interior and figure out things like music, and fine tuning the placement of dancers and bros in the face. Additionally, I need to decide how the game is going to open up. I'm thinking a start where the player starts in the narrow hallway and has to pick up the needle from the wall before they can advance further.

### PolyCount ###

[Thread](https://polycount.com/discussion/205397/wip-forklift-critique)

In this thread, a person wanted to challenge themselves and work through the entire modelling pipeline for a professional
3D game asset. In this case, they chose to work on a pretty realistic forklift, based off a few reference images. To do the core modeling, they used Maya, and then to do the finer modeling like the steering wheel and chair, they sculpted using zbrush.

Overall, the feedback from people has been positive and constructive. People are advising him to have a to-scale human model imported and placed next to the forklift, so that the creator can always have an idea of proper scale. Others are just complimenting and saying what the model reminds them of. It definitely seems like the scaling model advice seems to be the most helpful, and others are commenting seconding the original comment, advising the same.

### 10 PRINT ###

The difference between Platform Studies and Critical Code Studies is most aptly described by their difference in scope and specificity. Platform studies dives into the lower computational aspects of the platforms that specific programs are developed for and run on. Critical Code Studies, however, combines several difference methodologies to look at pieces of code in the fullest context possible. In the words of the authors, it is "the application of critical theory and hermeneutics to the interpretation of computer source code."

The 1 in RND(1) produces a random number based on the seed. Which mean if RND runs after startup, it will always produce the same first value: 0.1855..... This means that the output of 10 PRINT is actually always the same? I think... still a little bit confused here.

The output of 10 PRINT is a procedurally generated maze made from consecutive lines of the '\' and '/' characters next to each other. It works specifically well for the commodore 64 terminal font, because these characters take up the entire height of each line, and there is little to no leading in commodore 64 text. A maze like this could be used fro a roguelike type game that relies on a procedurally generated map to operate.

### 10 PRINT PORTS ###

To be totally honest, I didn't really like any of the ports, especially the newer JS and Perl ports. Out of them all, the Apple 2 port was my favorite because it was the closest to the original. I mean, they even shared the same processor.

An esolang is shorthand for an "esoteric language" or more specifically an esoteric programming language. Esolangs mainly exist to push or stretch the concept of a programming language as far as it can go. Some esolangs, like PATH, can produce outputs which can then be fed back into the interpreter/compiler as inputs, although often with vastly different results.

Whitespace is my favorite of the esolangs listed on the site, as it serves a potential extra function besides just existing to "amuse and confuse," as stated in 10 PRINT. These programs could totally be hidden in other programs as mentioned, or obfuscated extremely easily. In a way they are obfuscation incarnate in the realm of programming languages.

### Prototypes ###

The prototype in example 2 is more or less a "look and feel" prototype. This is because the main purpose of this prototype was to see how user's would be able to move and rotate a specific piece of furniture around within a 3D space. The programs used to create this prototype were not the same as the tools that would be used in the manipulation, but that's okay! The purpose of this prototype was just to test out how the UI/UX might function.

Example 10 was also a "look and feel" prototype. This one is more straightforward, because the artifacts purpose is so simple... it's just a box used to hold pizza. But it works perfectly because the pizza box is more or less the exact same shape of a portable computer that an architect would use to carry around to different potential planning sites. The designers had the user walk around and hold the pizza box over a set period of time to see how a laptop of the same size, shape, and weight would feel.

Currently, the prototype I'm working on is a combination of "implementation" and "role." There is absolutely no art pass yet or "juice," like audio-visual effects, so it focuses primarily on the types of situations that the sticky-ball mechanic would function in, and the actual code behind that mechanic. Once the actual implementation is figured out, I would imagine we'll move onto an initial art pass / "look and feel" prototype.

### 11/13 ###

Besides Git, which is isn't even all that bad, I think things are running pretty smoothly. It's difficult with Katamari, because it feels like we are kind of in a rush to get all of the basic mechanics done so we can start modeling and texturing all of the 3D assets that will be in the level we're recreating. My generally understanding is that art-passes come near the end of the development process, but I think it would be dangerous to start working on all of the models and stuff late in the process.

Luckily, everything is really low-poly so we don't have to spend all that much time per asset. I think with the combined group effort we'll be able to tackle it without a doubt. It can sometimes be difficult to divide up the workload in the most efficient way possible, but in general, I think a lot of the people are eager to be done with some of the more technical programming stuff, and happy to start working on all the 3D assets.

### 11/27 ###

The code review went well overall. More than anything, it made super clear the importance of commenting, as well as the usefulness of USAGE and INTENT messages at the beginning of the script. Additionally, it was a reminder of how difficult it can be to have multiple people working on different scripts that all need to be cohesive in one system.

As a group, I think we've done a really good job divvying up the workload, and have allowed people to focus in on the things they feel the strongest at, or have the greatest desire to work on. Personally, I think I've done a good job ensuring that all of the different systems work cohesively together, as well as giving Maya advice, since I am currently taking 3D modeling and therefore have a lot more experience working in Maya.

As a group, I can't think of anything big we could be doing better, besides improving our out of class communication. Our slack channel is pretty dead. Personally, I could put more time into Modeling, as well as actually implement the starting screen that I've been claiming to do since the beginning.

### 12/3 ###

Overall, I think my feelings toward the project are a combination of excitement and stress. It was so cool to do a test before class ended on thursday with a few of the textures on the models and feel everything starting to come together. It's definitely always a watershed moment when things like textures and music get added to a game and it finally starts to feel like the real thing, or the idea you had in your head. I'm also stressed though, because we still need to actually box out the level and figure out how things will go, and good-feeling camera control is proving to be really tricky to perfect.

More than anything else, we've all had a really tough time getting used to the Git workflow, but we've gotten good at consulting all of the team before going to the internet or to you (Robert? the professor? who is this addressed to/for???) or Corey for help. Additionally, I finally thing we're starting to get the hang of Git and sourcetree.

### 12/11 ###

One particularly difficult task was rigging the Prince for Katamari. In my head, I had this really simplified idea of all the different things that went into rigging... it was something like "oh we just create joints where there should be bending or movement and that's that." I was very, very wrong. I hadn't even thought about the idea of skin-weight painting, which in retrospect seems ridiculous not to consider. Overall rigging and rerigging probably took me anywhere between 4 and 6 hours in total, because I kept messing up the rig and having to delete it and change the mesh and then re-rig.

When it comes to the project as a whole, I totally neglected to consider how difficult it would be to actually PUT TOGETHER a scene as cluttered and full of stuff as Katamari. Furthermore, I had totally overlooked the clever level design the creators of the game implemented, using the size/mass of different items as barriers to certain parts of the levels.
