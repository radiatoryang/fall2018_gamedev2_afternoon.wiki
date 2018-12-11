# Week 1 

## The Door Problem

### Which industry role(s) sound the best and/or worst to you?
Level designer seems like one of the better jobs, at least how the article portrays it. Rather than having to meddle in too detailed specifics or too broad generalizations, they have to figure out how the actual tools and features of the game are implemented. However, this does place the responsibility of accurately representing the systems, assets, and many other features of a game on them. This makes it a rather daunting proposition, as you are designing the way in which the player will experience the game on a fundamental level. But then you have to consider that UI/UX is even more responsible for this, so if they don't pass the buck, a level designer won't be able to do too well.
    
### Which role(s) was surprising, boring, easy, hard, cheap, expensive, or ____?

I was surprised at the difference between a sound designer and an audio engineer. I had just sort of assumed that the implementation of sound in a game would go hand in hand with the creation of that sound, but looking at the jobs split up like this it makes it much more obvious that these are really two separate tasks. It would be interesting to be really good at audio engineering but not be able to create proper sounds in the first place. I guess that's the audio equivalent of not being able to draw but being amazing at composing a scene artistically.

# Week 2 

## 3D Graphics: Crash Course CS #27

### Why do we rely on triangles instead of quads (squares) in 3D graphics?

They are used for simplicity because you only needs three points to define a plane, therefore a quad would be superfluous. Also, triangles allow for more interesting shapes than squares.'

### What’s the difference between Painter’s Algorithm vs Z-Buffer?

The Painter's Algorithm sorts the list of polygons, while Z-Buffer does not, just relying on comparing whether the next polygon to be drawn has a higher or lower distance than the recorded distances stored in an array.

### Look at a physical surface near you. What is it? If it were in a video game, what is its surface normal in Vector3? Why?

The surface normal of the wall is (0,0,1) because it is facing the horizontal, and if it were turned 90 degrees it would be (1,0,0) instead.

### Pick a part of the video where you thought either "wow that makes so much sense" or "wtf is that, why would you do that?"

I was most surprised at how simple scanline rendering was. While its output isn't the best quality without anti-aliasing (which again seemed like magic before this video), I just never tried to think about it so seeing that its as simple as just coloring in on the screen is just so weird to think about. It also inspires me to make some FPS with the least number of pixels as possible.

# Week 3

## Messing Around in 3D Studio R4


### Why do you think the user make renders at 2:22 and 3:18? Why do you think we don’t regularly make renders when working in Maya today?

The user has to make a render so they can have any idea what the 3D object looks like at any other angles. We don't need to make regular renders in Maya because we can easily rotate the view of the object, but back then when they didn't have the processing power they needed the object rendered to be static so they could view it.

### Which functions / buttons from 3DS 4 are in Maya too? Name at least 3 similarities.

Both have rotate, move vertex, and my favorite button, bevel. There are actually more similarities than I thought there would be.

### What year is 3DS 4 from? Google / name two 3D games from that year.

This version is from 1994. Doom II, the first Elder Scrolls, and Marathon all came out that year.

### Do you wish you were alive making 3D back then, or are you thankful you are learning 3D in 2018?

No, I am so very, very glad that I am as spoiled to have been making 3D now. Time travel is trash.

# Week 4

## First week of Midterm and gamejam reading

### Which of Michael Brough's steps seem most important to you? why?

I'd say the most important step is to always keep playing your game so that you don't find yourself up late working on a system that doesn't only not fit with the rest of the game, but drags the rest down with it. 
### so... what is your midterm game concept? (2-3 sentences maximum)

My midterm game is Drunk Text Your Mom Simulator 2017, a game where you have to awkwardly move thumbs about to input buttons on an in-game phone with your (actually my) mom. You are walking down the street at the same time, drunkenly avoiding tripping over fire hydrants and running into cars at crosswalks.

### what will happen in it? how big will your game world be? can you build all that?

Since it's a scripted series of texts that the player gets and can write, the length of the game isn't too worrying. With some prefabs and quick perlin proc gen I can throw together a street that will last far longer than the short conversation the player will be having.

### what will be hard to make? foresee any difficulties? what do you need to learn to do?

The biggest issue is probably going to be modelling it all, but I need the Maya practice. Also making sure that all info in the game is telegraphed to the player in the best way possible, so they're not super confused about what is going on.

# Week 5

## Second week of Midterm

I most feel what he mentioned about not being able to estimate tasks. I'm working on a game with a released build and devlog everyday of October and its made me realize just how long something simple could take if you force yourself to be done with it in a single day.

This week I spent a while "researching" so now I have a better feel for how the player should move and react to obstacles. I also spent a bit of time on the dialogue. All the main features are in, now it's a matter of fine-turning their implementation and making everything look and feel nicer. Over the next few days I'm planning on making the obstacle generation not be as annoying and to include better responses for dialogue. Probably the biggest hassle is going to be making the 3d models for everything, but I had some rough sketches of how I want everything to look, so hopefully they can all work out well.

# Week 6

## Polycount??

### [Thread](https://polycount.com/discussion/200434/wip-3d-elesett)

### What kind of 3D asset did they make? What techniques did they use to make it?

So this guy spent most of the thread making incredibly detailed models of a knight in armor and a bug. While he supposedly had most of the design done in the first couple days, he still managed to spend an incredibly long amount of time just fleshing it out. Like, I thought it would be done and then he would come up with something that was even more detailed. He eventually started using Fibermesh to get fur in, which just took the whole thing to the next level. 

### What kind of feedback are they getting? What was the most important feedback?

Despite this guy constantly saying he wants comments and criticism, he doesn't really respond super well to it? Someone asks him to get better colors/contrast and he just like... argues with them instead. He does respond well to criticism not in the thread, but this very well could have just been him noting his own stuff about how the proportions of the character were off at the joints. I mean, he was right, and he fixed it, so that's what matters, right? However, looking at his 'final' model, I can't help but think that the colors/contrast is just a bit off.

# Week 7

## 10Print

### What is the difference between platform studies and critical code studies?

Platform studies focuses on lower computation levels (what hardware the code is run on), while critical code studies focuses on interpreting the code itself through critical theory and hermeneutics.
### In the “RND(1)” in 10PRINT, What does the “1” do?

It is the seed that the RND function uses to generate pseudo-random functions. It is why the code generates the same order of characters each time it is run.
### What does the 10PRINT result resemble? How would you use it for a game?

It's a labyrinth! You could definitely use it to make a sort of maze for the player to explore, although they would be pretty upset with the current iteration considering there's not something curating the content. Some application of cellular automata could make the maze feel a lot better, honestly.

# Week 8

## 10Print Chapter 25

### Which of the ports do you like most? What does the book say about it?

The Unicode Perl port is the best simply due to the steep angle of the slashes. The book mentions that because you have to cast all the characters to Unicode, it runs slower than the ASCII version, but since we want to watch the maze generate in runtime, this could even be desirable in some cases.
### What is an "esolang"? What's the point of an esolang?

Esolangs are weird programming languages that are made for lots of reasons, but usually to point out something interesting/odd about programming itself or to comment on something in the world
### In this list of esolangs, which is your favorite / which is most interesting to you? Why?

Grass is honestly the best one I've ever used, just because of A E S T H E T I C. Also being able to just write a nonsense list of w's and v's and kinda know what they mean is pretty fun.

# Week 9

## Prototypes

### What type of prototype is example 2, and why?

Example 2 is a look-and-feel prototype made to get an understanding of how people interface with the design. This is most similar to our game design techniques of iterating and playtesting the games we're working on.
### What type of prototype is example 10, and why?

This is also a look-and-feel prototype, but rougher. It is more trying to find out how the feel of the weight of the computer, so since they're only testing that, it doesn't matter that the pizza box has no other similar traits to the computer they're designing.
### What kind of prototype are you making for the final project, and why?

We're doing an integrated prototype with the pile metaphor, because we are attempting to capture a vertical slice of the video game we are making. All aspects of the part of the game we are trying to make need to be present.

# Week 10

## Week 2 Devlog for Overcooked

I was supposed to get all the item combination and cooking done. While they're technically functional, they definitely need a lot of refinement. It's honestly just an issue of time due to unforeseen circumstances that came up in the last week. The next week will include this refinement as well as better integration of Teague's Order system with my item code. Hopefully this goes will, but as we all know, that sort of stuff doesn't go super well on the first try. I also need to make my Maya model at one point and if I want it to be at the same level as the ones made by Alex. I'm a little concerned now about making the game feel how we want, but I definitely think we still have enough time to make something worth something.

# Week 11

## Week Something Devlog for Overcooked

### How did code review go? did you learn / realize anything about any part of your project, or workflow?

Code review went relatively well, I just realized that my standard method of nesting a BUNCH of if statements and for loops inside of each other can be a little confusing. I'm just used to it by now. However, it seemed like my code could be parsed relatively well.

### Talk about one thing you are doing well

Pretty much every system I've implemented, I've tried to make it work in such a way that it could be used for something else outside of this project, so I'm pretty excited about stealing some of the spherecast picking up code for future stuff.
### Talk about one thing you need to improve; how are you going to improve at it?

I've been pretty bad about actually giving this project the time it deserves, after I work on my other 3 group project finals. I'm definitely going to work on that by actually scheduling time out this week to work strictly on this project, rather than just whenever I'm done with the others.

# Week 13

## Week Something Else?? for Overcooked

### Emotionally, how do you feel about the project right now? are you depressed? worried? optimistic? excited?... and why do you feel that way?

I think we're in a good place? We have a lot of time left and a majority of the mechanics done. We haven't really been able to test and finetune anything because most things won't work if other things aren't working at the same time, so once thats the case we can really get going. It is very unlikely that we will end up without a functioning end product.

### Talk about one specific problem that happened with the project, and how the group fixed it

We've had to redefine how items work in the game a few times and this has led to us having to refactor all code that interacts with it across the board. As a group, we've done pretty well with having to modify many different scripts in one commit in such a way that no one is locked out of work they need to do due to poor management in this refactoring.

# Week 14

## It's a Week

### Talk about one task you completed, and how long it took -- it probably took longer than you predicted... why? was anything surprisingly difficult or tricky?

So I knew from the beginning that getting the display of the UI to go as smoothly as it does in Overcooked was going to be difficult, but the more I worked on it, the more difficult it seemed. I thought it would be over in about an hour, but I didn't really have something I 'liked' until about 3 hours in. It was basically an issue with the whole UI canvas unit numbers being entirely different than Unity units and different on different screen sizes... for a reason that technically makes sense but is annoying when you're trying to get stuff to, y'know, work.

### Talk about a mistake you made or a misunderstanding you had about the project... when did you realize it, and how did you resolve it?

A pretty big misunderstanding I had was how the movement worked? I made a demo of it pretty early on and thought it worked kinda well but then realized that it would never actually work when two different players were in the same scene. After talking about it, we decided that the best solution was to put Jon on movement instead since he was better at that sort of thing. Delegation wins out.


