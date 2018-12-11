# Devlog 1: The Door Problem
### Which industry role(s) sound the best and/or worst to you?
Out of all the roles that England listed, I believe the best sounding roles that align with my interests are: the Creative Director, Art Director, and Character Artist. All three roles are appealing to me because they offer some part of creative freedom in the process of creating a big game. I want to have creative and artistic input on the game so that it may be unique and juicy. The artistic direction of a game is crucial to its success. Nonetheless, all the roles that are listed are part of making a game, and almost cannot exist without another. Monetization Director? The company needs to make money so that they can support themselves, as long as they do not exploit the playerbase. CEO? Somebody needs to make decisions and talk to investors about their game. Everyone is important to some extent, and I can't imagine singling out a role so unimportant that it is the "worst" role to be. 

### Which role(s) was surprising, boring, easy, hard, cheap, expensive, or ____?
What I found surprising and confusing about England's interpretation of roles is how the distinct the Game Designer, Level Designer, Combat Designer, and Systems Designer are. She mentions in the first part of her essay that her role as a game designer is to decide:
> Where do enemies come from? Do they run in from doors? Do those doors lock afterwards?
> How does the player open a door? Do they just walk up to it and it slides open? Does it swing open? Does the player have to press a button to open it? 

I'd imagine that these problems must be discussed and collaborative with the level, combat, and systems designer to the point where their roles indefinitely blend together. Who has the superiority in making decisions then and how does this process actually go down? 

# Devlog 2: Crash Course CS

### Why do we rely on triangles instead of quads (squares) in 3D graphics?
The triangle is the simplest way to draw a plane and more flexible in making other shapes. 

### What’s the difference between Painter’s Algorithm vs Z-Buffer?
The Painter's Algorithm renders from the background to the foreground. Z-buffer checks the value of the distance of a graphic/shape and determines what color is in front of another before coloring it. 

### Look at a physical surface near you. What is it? If it were in a video game, what is its surface normal in Vector3? Why?
My table would be facing the Y axis, so the surface normal would be (0, 1, 0)/ 

### Pick a part of the video where you thought either "wow that makes so much sense" or "wtf is that, why would you do that?
The concept of Anti-Aliasing was intriguing and useful for me outside of the concept of 3D graphics. Even when I make 2D art, games, and fonts, this is something that I can consider to make my game look smoother and nicer on a computer screen. In fact, its almost amazing how our eyes enjoy this simple act of smoothing/blurring an edge and perceive it as better graphics. 

# Devlog 3: Messing around in 3D Studio R4

### Why do you think the user make renders at 2:22 and 3:18? Why do you think we don’t regularly make renders when working in Maya today?
They had to check if the 3D object works and looks right. They can't always imagine what the white lines look like.

### Which functions / buttons from 3DS 4 are in Maya too? Name at least 3 similarities.
The UX is pretty similar as Maya also has the top, front, left down views. Rotation and camera movement looks the same. There are also buttons to make certain primitives

### What year is 3DS 4 from? Google / name two 3D games from that year.
1994: Doom 2, Elder Scrolls Arena

### Do you wish you were alive making 3D back then, or are you thankful you are learning 3D in 2018?
If i was alive back then I'd probably stick to 2D games

# Devlog 4: How to do a GameJam

### which of Michael Brough's steps seem most important to you? why?
I think concept is most important to me, because a good and exciting concept will result to me having more passion to work on it. Getting stuck with a concept that doesn't really excite me does not motivate me to work. 

### so... what is your midterm game concept? (2-3 sentences maximum)
I think I'm going to recreate the horrific memory of middle school me, experiencing a power outage the night before a big art project was due. The player needs to find enough candles in my bedroom for me to be able to work on the project.

### what will happen in it? how big will your game world be? can you build all that?
It will only be my bedroom, which is quite a medium-sized room. The player needs to dig underneath pillows, look in drawers, and go through shelves in order to find the small candles and lighter. 

### what will be hard to make? foresee any difficulties? what do you need to learn to do?
I think the hardest part would to be making the cluster of furniture and making them have physics that work. I need to also learn how to make the player grab things and throw them.

# Devlog 5: "10 Things I Learned In One Year Of Keeping a Devlog" by J. Kyle Pittman

### which of those 10 things resonates with you? why?
Pittman writes about the difficulty of estimating tasks and advises against it when solo developing. This is extremely true for me when I try to finish a project by a deadline, and fail to implement everything I wanted to do. Or, I'd work on one thing, and then have no time for another. 

### write a 100-150 word devlog entry about your midterm project
Last week, I worked on the general movement and the layout of the room. I also made the throw/grab mechanic, but I think I will redo it because I used unity physics rather than the raycasting which we learned this week. Raycasting would be a lot more precise and fitting for my project so I would need to do that as soon as possible. I feel like my progress is sufficient given the small scope of my project. However, I'm planning to implement more things in the future.

# Devlog 6: Read a thread at Polycount 
### Choose a thread with 10+ posts that interests you, and link to it, then write 100+ words about it:
https://polycount.com/discussion/202725/persona-3-5-dungeon 
This is the polycount thread that intrigued me, not only as a Persona fan, but because was interesting to see them slowly and meticulously tweak an atmosphere similar to how I want my game to be. The original poster had a good foundation when they first started posting on the thread, having a basic structure of the room and hallway. The next post showed a massive difference when they started to apply textures and models. Now, they had to start working on lighting, which was arguably the most interesting part of the thread because they just kept changing everything. What started off as a simple blueish grey, low contrast scene became something very vibrant and uniquely horrific in its own way. Of course, they were working off a source material, but it really made me realize how important lighting can be.

### What kind of 3D asset did they make? What techniques did they use to make it?
The most interesting thing I saw them make was the room itself, which had a lot of poles, nooks and ceiling grids that really made the space feel real and interesting. They started off by blocking out everything with rectangles, and eventually replaced them with more complex models.

### What kind of feedback are they getting? What was the most important feedback?
Unfortunately, the OP did not get a lot of feedback from the community, it was mostly from outside sources. I believe the most important feedback talked about was about the lighting, where they were using to much blue hues and yellow hues for lighting, whereas it should have been mostly green. 

# Devlog 7: 10PRINT

### What is the difference between platform studies and critical code studies?
Critical code studies (or CCS)  is the application of critical theory and hermeneutics to the interpretation of computer source code 
Platform studies interprets computer code is approached as a cultural text reflecting the history and social context of its creation.

### In the “RND(1)” in 10PRINT, What does the “1” do?

When RND is given any positive value (such as this 1) as an argument, it produces a number using the current seed. This means that when RND(1) is invoked immediately after startup, or before any other invocation of RND, it will always produce the same result: 0.185564016

### What does the 10PRINT result resemble? How would you use it for a game?
The 10Print result looks like intricate pattern or maze of some sort. In games, it can be used for procedural generation, mazes, etc. 

# Devlog 8: 10PRINT ch 25 "PORTS TO OTHER PLATFORMS" 

### Which of the ports do you like most? What does the book say about it?

The Unicode Perl port looks like my grandmother's kitchen backsplash. It's the most unique one out the the other ports, and it certainly catches my eye as I wonder around the pattern like a maze.

### What is an "esolang"? What's the point of an esolang?

Esolangs are programming languages designed to be weird and interesting, pushing the boundaries of computer programming. It does not have practical use compared to other languages, but it's proving a concept that software can be art or making statements about language design.

### In this list of esolangs, which is your favorite / which is most interesting to you? Why?

I like brainfuck because of the concept, and I would learn it just to mess with people. But maybe learning it itself is how the creator is messing with us??

# devlog 10, "What Do Prototypes Prototype?"

### what type of prototype is example 2, and why?

Example 2 was made to test a user interface for a 3D space-planning application. It was made to work only with the chair data shown: a set of images pre-drawn for many angles of rotation.

### what type of prototype is example 10, and why?

Example 10 is a Pizza-box prototype of an architect’s computer. They gave it to architects to carry around and see if it was a good shape, weight and and size.

### what kind of prototype are you making for the final project, and why?

I think we're working on an implementation prototype, not focusing on overall look and usability yet.

# Devlog 10: reflect on your project, ~100 words
### other than the giant Git mess this week, how else are you feeling?

I'm feeling good about my group project mostly because we've done so much in the last week. I personally have had problems with opening Maya and Unity but everyone else is very ahead of the game.

### what are you working on this week? is there anything you don't know how to do?

We still haven't decided what portion of the game we're cloning yet, which was a big mistake because some of us have done assets for the whole game rather than the part we are doing. I made most of the map but I'm not sure if I needed to.

# Devlog 11: project check-in
### How did code review go? did you learn / realize anything about any part of your project, or workflow?
Code review was very helpful, mostly for my group members. I hadn't coded much because I was working on the map layout first. Looking at other people's code and Robert's feedback will definitely help me realize how to write my code later on. 

### Talk about one thing you are doing well
I think I was pretty decent at blocking out the map and working on my own. Nonetheless, I work hard to communicate with my team and we often try to cheer each other on. Our team works together well and stays positive throughout. 

### Talk about one thing you need to improve; how are you going to improve at it?
We are still having some troubles with Sourcetree and merging conflicting changes. I'm trying to seek help as much as possible 

# Devlog 13
### emotionally, how do you feel about the project right now? are you depressed? worried? optimistic? excited?... and why do you feel that way?
I feel optimistic but also stressed out because there are only around 2 weeks left. I know that we won't get most of what we wanted done, but that's just the nature of game development and I will be satisfied with whatever we have.

### talk about one specific problem that happened with the project, and how the group fixed it
We had some problems with different versions of the map scene file and not being able to merge on github because of conflicts. I talked to Robert and Corey and managed to fix the merge conflicts and created multiple map scenes that we will now be able to draw from and put together in the final scene.

# Devlog 14
### talk about one task you completed, and how long it took -- it probably took longer than you predicted... why? was anything surprisingly difficult or tricky?

I've been assigned to do the 3D models for the weapons for a while now, but I haven't gotten around to it until this week because there were so many other things we had to do beforehand. Even though I did it now, we haven't gotten around to implementing it in the actual game because Jill isn't fully rigged yet. Overall, I had a lot of fun modelling the weapons and furniture. There's still a lot I have to do but hopefully I'll get most of it done before the deadline.

### talk about a mistake you made or a misunderstanding you had about the project... when did you realize it, and how did you resolve it? 

I made lots of mistakes when I was making the original map layout. I didn't know about things like the impossible rooms (rooms that make no sense in the map, but exist within the game) until I was completely done with the layout. Other problems with scale, size of walls and ceiling height also emerged. McKenna fixed a lot of the issues later on so I am really grateful for such great teammates. 