## Devlog_14
PROJECT UPDATE

Talk about one task you completed, and how long it took -- it probably took longer than you predicted... why? was anything surprisingly difficult or tricky?
* I worked on the AI controller for the random mice and snails running around the level. The player can't interact with them but it adds immersion and is pretty cute! It took maybe 3-4 hours, including debugging stuff. It definitely took longer than expected because there were features that I had to keep adding in that I originally didn't plan for, such as making sure that the AI didn't create impossible new destinations. Figuring out how to do that was the trickiest part, but I used raycasting, so it wasn't too difficult overall.

Talk about a mistake you made or a misunderstanding you had about the project... when did you realize it, and how did you resolve it?
* There were a few days where I didn't realise that I was accidently working on master on GitHub. So I had to discard all my changes and redo everything on my own branch. That was really frustrating because my Unity was also lagging really bad, so everything was taking 3x as long as it normally would, but thankfully I had only been importing models and applying their textures, so it wasn't too bad and I was able to reimport everything fairly quickly.


## Devlog_13
PROJECT UPDATE

Emotionally, how do you feel about the project right now? And why do you feel that way?
* Right now, I'm excited but also a little worried and stressed! It's coming together and we've made a lot of progress, and of course it's always super exciting to have a working playable prototype, but it's stressful to think about how much work we still have to do under the little amount of time we have left. I think it's definitely manageable but we're going to really have to get down to business and work hard to finish up the game fully in the next two weeks!

Talk about one specific problem that happened with the project and how the group fixed it.
* I think the biggest problems that we've faced as a group have all been Git related. None of us have had a whole lot of experience with working with SourceTree and GitHub in a large group, so it's always stressful to pull and push and merge our projects together. Recently, a member of our group, acting under misinformed guidance, accidentally deleted something from their SourceTree. That ended up messing up their project file and they were missing a lot of models that another group member had made. So we all made sure to communicate and not do anything with pull requests or Git while this problem was being solved with the help of Robert. Now, we all make sure to communicate really thoroughly with one another and always double check before making any big changes to Git. 

## Devlog_11
PROJECT CHECK IN

How did code review go? Did you learn / realize anything about any part of your project, or workflow?
* It went well! Definitely helped me to understand my group mates code, and how to let them know if I thought some parts of their work was confusing or vague. The biggest thing that I took away was how important it is for me to write comments on my code not only so that my team members know what I'm doing, but also so that I don't forget what my code is doing when I look back on it weeks later! It's helped make my code cleaner and easier to read/understnad.

One thing I'm doing well: 
* I think that my group as a whole is making really good progress in our project! We've got pretty much all the core mechanics done, and most of the coding is done or well underway. We're also almost done creating the maya models, so I'm really happy with how well we've been working together and progressing. I think personally I'm proud of the scripts that I've coded because I was able to apply ideas and techniques that we learned in class and develop and expand upon them to fit our game better. I also enjoy working in Maya and think that the quality in my models have been slowly improving too.

One thing I need to improve, and how to improve it:
* Still working on being more clear with my code. I've been adding more comments and generally try to do everything as simple as possible, so that's helping, but I definitely need to add a lot of documentation so that my group and myself all know exactly what my code does and intends to do. I think communication is also something that can be improved for my group. We don't always explicitly assign tasks so sometimes people don't know exactly what they're supposed to do, but we still all manage to contribute (usually if there's nothing else specific to do, we just revert to creating more Maya models since there's so many required for Katamari).

## Devlog_10
PROJECT REFLECTION 1

So far, I think that the project is going well! We got a lot of coding done the first week, and Katamari's mechanics are pretty complicated but there's not a lot of them so I think we're making really good progress. I worked on the camera controller and making sure that the camera followed the player while also rotating correctly and updating the player's transform.forward to always face the same way as the camera. Since I finished that, I've just been making Maya models since that seems to be the bulk of our work for the next few weeks. I struggled a little bit with the coding and Maya models, but it's all been fixed now. I'm still getting used to modeling in Maya and figuring out digital 3D sculpting, but I think it's going along well. I'm glad to have this practice. Also, I'm not too sure how to texture, but our group has decided to make all the models first before we go in an UV and texture, so I guess we'll cross that bridge when we get to it. Yeah, overall I'm happy with our progress and so far it doesn't seem like we'll have any big issues!


## Devlog_09
WHAT DO PROTOTYPES PROTOTYPE

What type of prototype is example 2, and why?
* It's a look-and-feel prototype for 3D space-planning application. It was exploring user interface elements to explore and visualize its future role. The purpose was to get feedback from users as quickly as possible as to whether the look and feel of the user interface was good or not.

What type of prototype is example 10, and why?
* 10 is a pizza-box prototype of an architect's computer; it was also a look-and-feel prototype. They weighted the pizza box and had a user carry it around to see if it was a good size/shape/weight for a computer. It was a quick easy way to get immediate feedback on the user experience and look-and-feel of the product.

What kind of prototype are you making for the final project, and why?
* I think it's an integration prototype because it's being built to represent the complete user experience of the game. It's not purely the cosmetic look-and-feel of the game, but also the mechanics and how it works (implementation).


## Devlog_08
10 PRINT: PORTS TO OTHER PLATFORMS

Which of the ports do you like most? What does the book say about it?
* I liked the Unicode Perl port of 10 PRINT because the characters overlapped, creating a more enclosed sense of a maze. There are no gaps between the slashes, like other ports or even the original 10 PRINT maze, so it actually looks like a maze. They did this by using characters 9585 and 9586 in Unicode to better approximate the PETSCII characters.

What is an "esolang"? What's the point of an esolang?
* A esoteric programming language is one designed to test the boundaries of computer programming language design as a proof of concept, a hacking interface to another language or even as a joke. It's not intended for mainstream programming or use and usability is rarely a goal. It's aim is to remove/replace conventional language features while still maintaining a language that is Turing-complete.

In this list of esolangs, which is your favorite / which is most interesting to you? Why?
* I like all of the ones that use full words and sentences, like Shakespeare, Rockstar (song lrics), Arnoldc and FiM++ (My Little Pony). Code is generally thought of as very hard to read or understand, especially if you don't know the syntax, but these esolangs can be easily read by anyone who knows English (although they might not know what the code is doing). It just seems very ironic, and is really entertaining to read in general!


## Devlog_07
10 PRINT: INTRO

What is the difference between platform studies and critical code studies?
* CCS is the application of critical theory and hermeneutics to the interpretation of computer source code; it's a set of methodologies for the exegesis of code. It uses source code to enter discussion about the technological object in its fullest context.
* On the other hand, platform studies focuses more on the lower computational levels on which the code runs (aka hardware/operating system, virtual machines). Helps show how concepts of computing are embodied in particular platforms and how it influences creative production across all code and software for a particular system.

In the “RND(1)” in 10PRINT, What does the “1” do?
* RND gives a random number from 0-1, but when it's given a positive value as an argument, it will always produce the same result. Therefore, the pattern produced by 10PRINT will always look the same.

What does the 10PRINT result resemble? How would you use it for a game?
* It creates a complex looking pattern that is always the same, and runs until the user stops it. Maybe this can be used for randomness in game, such as procedural generation, or things that need to repeat in patterns.

## Devlog_06
[POLYCOUNT THREAD](https://polycount.com/discussion/203009/finished-cyberpunk-skater-gal)

What kind of 3D asset did they make? What techniques did they use to make it?
* This person made a female cyberpunk skater girl character model. They used Z-Brush. They mentioned a lot of 'baking', although I have no idea what that means, and a lot of UVing. They first modeled the character in Z-Brush, made sure it was how they wanted it topographically and then went in and textured it.

What kind of feedback are they getting? What was the most important feedback?
* They got some feedback on anatomy and how her clothes weren't fitted as well. Most of the feedback was based on the colour and how her neon clothes draws your eye away from more detailed areas, like her face. They suggested toning down the neon in her clothes, or maybe adding more intense makeup to her face, but in the end the artist just kept it the same anyway.


## Devlog_05
10 THINGS I LEARNED IN ONE YEAR OF KEEPING A DEVLOG

Which of those 10 things resonates with you? why?
* "Keeping a devlog forces me to schedule my time better." I think that keeping a devlog is a great way to keep you accountable and motivated to continue working on your project, especially when you're feeling especially discouraged or uninspired. I've recently started an art instagram, and just wanting to post consistently has encouraged me to draw daily, when I may not have otherwise. 

* "My progress is more apparent to myself." It's nice to be able to look back and reflect on your progress and change in thinking over time. Sometimes we don't realise how far we've come until we really analyze our past selves. Keeping a devlog with updates seems like a good way to keep track of if you're keeping up with your goals or not.

What did you do last week?
* I did the most essential coding and prototyping. I made a single floor plan in which the player moves around, and can interact with some basic objects (placing down the food bowl and putting up posters on each pole). And I coded all the UI stuff, which I will continue to build on as more of the story is developed and created. Also I made the cat come back once all the posters are up.

What are you going to do next? Do you have any concerns?
* I want to make the level much bigger and allow for exploration as the player puts up posters. I'd like to add some internal dialogue to show the character's thought process, and maybe make the player think that if they search hard enough while putting up posters, they'll be able to find the cat. Also, I want to start working in Maya to make some of the essential models too.

* Main concern: I want to make a compass (like some other students did for the treasure hunt homework) that allows the player to always know which way is home. The fog is very thick (reflecting on getting lost / trying to find lost cat) and so the bigger I make the game, obviously the harder it will be for the player to return. So adding a compass (maybe one that pops up when you hold down a key so it's not always screaming at you) would be helpful for players who get lost. 

* Another concern: I'd like to figure out some way to have my game fade to black, and then fade back in, just to show that time has passed between placing all the posters and my cat coming back home. Not sure if this is accomplished through code or .. something else? No idea, honestly.

How do you feel about your progress so far?
* Pretty good! My game isn't mechanically very technical or complicated, it's more narrative and aesthetic-based, so I think that the scope is definitely manageable for 3 week project. Coding definitely stresses me out and I would love to just spend all my time modeling in Maya instead, but I think the goals and ideas I have left to code can definitely be done (with help). :)

## Devlog_04
HOW TO DO A GAME JAM

which of Michael Brough's steps seem most important to you? why?
* I think the steps that are most important are conceptualizing the idea of your game, actually making it into a game, and definitely playtesting it a lot (also get others to playtest it and give feedback) so that it can feel as real and good as possible.

so... what is your midterm game concept? (2-3 sentences maximum)
* I used to have a cat back in Singapore that loved to go outdoors, and would often disappear for various amounts of time. One time, we didn't see him for a few months and got really concerned, so the game is the player looking for the cat and interacting with the environment to do so (putting up posters, leaving out food, searching around, etc).

what will happen in it? how big will your game world be? can you build all that?
* It'll mostly be a narrative game, where the player just walks around and has simple interactions with the environment. I think I'm going to focus mostly on creating the environment and atmosphere to accurately reflect the stressful emotional state I was in when searching for my lost cat! 
* I'm going to try to make my old apartment, plus maybe some limited areas in the parking garage and apartment complex field/pool area. Hopefully it's do-able? The most important would be the entrance to my apartment and some areas outside, so the player can move between the two. If I have time, I'll try to model it all but I know what I can cut if necessary.

what will be hard to make? foresee any difficulties? what do you need to learn to do?
* I don't think the mechanics and overall structure of the game will be too difficult -- it might just be slightly time consuming to model large areas. But I think the most challenging part will be creating my narrative accurately to reflect the atmosphere, mood and emotion of the time. It was a pretty personal time for me so I hope I can get that idea across seriously.
* I'd like to figure out some way to show that time has passed. Maybe some sort of fade out? Don't know how to code/do this.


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