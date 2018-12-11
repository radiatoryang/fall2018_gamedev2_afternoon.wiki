**Week One: The Door Problem**
Full disclosure: More than anything else, I enjoy being able to create pretty things, whether visually or with words. In the Door Problem, all of the roles that let you do that were the ones I gravitated towards: concept artist, environment artist, writer, character artist. The mid-range roles I'd consider but not choose first are the design ones, like lighting designer, UI designer, level designer, FX artist. The management roles sound a bit boring, but I'm sure they'd pay well. At the lowest tier would be the programming roles, both because I didn't understand them and because I don't like working with script. Would do it if I had no other choice, though. Community manager would be alright, I don't mind working with people. But overall, an artist or writer would be top-tier enjoyment and play to my skills the most.

I was surprised that the producer is a monetary role. Honestly, I think I just didn't know what a producer was until reading this, because now that I think about it, it makes sense, but. Whatever. I'd say the boring roles are the heavy mechanics, finance, and system based ones – combat designer, monetization, network programmer, release engineer, etc.

**Week Two: 3D Stuff!!** (sorry if this doesn't make much sense, have a cold and brain is fuzzy)
1. A triangle (polygon) is minimalistic enough to not be too hard on a computer to render, while also being more guaranteed to have two line intersections in its surface. As a personal artist note, triangles are also a lot easier to make into a curved surface than any other shape.
2. A painter's algorithm just checks the z-coordinate to see which is farthest away, then renders that first. A Z-buffer constantly checks every pixel's distance with a map that exists in memory, each set automatically to infinity until a polygon says otherwise.
3. I've got a desk next to my bed. If it was in a video game, the surface normal would be pointing upwards, and as it's near two windows, there's always a light illuminating its surface partially (even at night, thanks NY.)
4. I was actually super surprised by the fact that they use anti-aliasing in 3d, too. I'm no stranger to it, because I draw a lot and it's the digital painter's best friend (until the paint bucket is involved), but now that I think about it, it makes just as much sense in 3D.

**Week Three, Super Late I'm Sorry Robert :( –– 3D Studio R4**
The user makes renders so that they can actually see what the object looks like, I think. Back in the Day(tm), you needed to render the object fully to see it in shaded mode, rather than just wireframes. The reason we don't have to do it in Maya is that we can see it in shaded mode at any point in time. 

The boolean tool exists in Maya, to cut out or add in shapes. There are vertices in both 3D programs, at the points of each line. There is a text functionality in both, as well.

3DS 4 is from 1994. The original System Shock and Doom II both came out that year.

I'm really, really glad to have been born in this era for a lot of reasons. While it's low on the list, nicely updated 3D technology is still on there. (I'd really like to try my hand at making a 3D object with just point-by-point drawing, though, it seems kind of neat and rewarding... if very challenging.)

**Week Four: Gamejams and Midterm!**
I'd say the concept stage is the most important of the steps listed in the article. The concept stage, more specifically, is where you set out the scope of your game, and scope is very, very important! I've had a lot of problems with it in the past, which is why I'm trying to stick to as small and concise a scope as I can. Like in the Great British Bake-Off where a really chill contestant wins Star Baker because he chose small-scale but well-pulled-off and not-basic bakes. If you're ambitious and you can follow through, good on you, but I know I can't follow through without it becoming a mess, so I'll stick to learning how to scope for my skill and challenge level.

My midterm game concept is a first-person game where you have your first D&D session today, but you lost your dice, so you have to find them and pick them up. Core mechanics are walking, text UI, and picking up things. 

It's going to be fairly simple, but still hard to make because of all of the things I've got to model and also because I'm behind in coding knowledge. While I get walking and mouse-look, as well as text UI, I have no idea how to make an object disappear and count a score when the mouse looks at it and the user presses a key, nor do I know how to make a camera crosshair to point at objects and pick them up. For now, I'll make them get destroyed when you walk over them, and we'll move from there. That's what friends, professors, and tutorials are for. 

**Week Five: More Midterm Stuff**
which of those 10 things resonates with you? why?
-The "scheduling time better" point absolutely resonates with me. I'm one of those people who constantly forgets about how much work needs to be done, and needing something to write about has actually motivated me to get more of my mechanics working. It's helped.

what did you do last week?
-I finally figured out how to pick up dice. The problems were that a) my character arm wouldn't move up or down with the camera; b) it was based on cursor input, and so was the camera, so it felt clunky and hard to use. I then locked the cursor to the screen so that I could use the same thing but with raycasting, and everything broke! All of the dice immediately snapped to my hand at the start. I tried for days to fix this and nothing was working, so I went back to my previous void OnMouseDown() code because it worked even with the cursor locked. Problem was, you couldn't see the cursor, so I made a crosshair using a handy Unity tutorial and everything was fine. I then started thinking about the end scene, so I have the laptop as the trigger for it; once you have collected all three dice, the laptop collider is supposed to turn into a trigger. When your arm object enters the trigger, the end scene is supposed to pop up. I tried using scenemanager for that, and it doesn't work, and also I can't figure out how to make an "if dicefound = 3, make the laptop collider a trigger" statement bECAUSE YOU CAN'T CONVERT AN INT TO A BOOL and Google has failed me. Also, there's a current cheat that I can't fix: any collider entering the dice tray ups the dicefound count, not just the dice objects. Not sure how to fix that. So those are my main problems right now: trigger won't cause the second scene to happen and I can't make the collider a trigger, nor how to make the tray a trigger for only a certain type of object. Right now, I'm gonna focus on fixing those problems, then focus on modeling the room, then hiding the dice and perhaps adding a hint script if the game is too easy. My concerns right now are pretty much all mechanics-based, because all of my problems cropped up in the past day (reeeeally bad time management on my part) and I feel in over my head with code.
UPDATE: Cursor doesn't lock to the center in built version of the game!!! Whyyyy!!

**Week Six: Midterm 3... The Redicening**
https://polycount.com/discussion/192027/demon-creature-wip I looked at this thread, and it caught my eye because I found the demon creature pretty cute. It looks like a little goblin thing, demonic and kind of adorable. They started with the base, then the accessories, then the textures and such. It looks like the feedback was mostly cosmetic, people splitting positives with smaller nitpicks and no very big critiques. The most important stuff happened very early on, with the texturing and base shapes. It seems like a lot of people were pushing the creator to stay as close to the ref as possible, so the more important things they were saying were referring to the reference and the relation to it. They also cared a lot about the color and textures, and that critique ended up becoming really detailed and specific. They kept mentioning that they had trouble with pinks and purples, so more people jumped in to help with it, which was nice.

**Week Seven: I'm Illiterate I Guess**
As a preface, this chapter made absolutely no sense to me. Maybe I'm just tired, or I need to be better at vocabulary. I didn't have a lot of time to focus on it, so I'm going to try and go back to it later.
1. From what I was able to get or guess, platform studies is a broader cultural study of coding and the platforms code is run on, and how that changes and contributes to our culture. In contrast, critical code studies looks directly into the code that is written, rather than the practice of coding, and zeroes in on the tiny little pieces that make up code as well as how those exist in a cultural context.
2. The "1" somehow makes the RND (random number between 0 and 1) produce the same result every time. I read over the paragraph a bunch of times and didn't get it, but that's my guess.
3. 10PRINT results in a mazelike thing, that we could very easily use in games for procedurally generating a maze or labyrinth.

**Week Eight: HHHHHH**
1. I know it's the first one, but I'm a fan of the Unicode Perl port. The book says it's close to the Apple II port in that it's worse than the original, considering the fact that in ASCII it's unconnected and in Unicode it overlaps a bit, but it looks like a nice, interesting pattern to me.
2. Esolang means esoteric language. They were created as a way to subvert, challenge, and test the limits and conventions of programming language design. The point of them is social commentary, against conventional computer culture, and honestly, I dig it.
3. I'm a fan of ArnoldC, because I've always been a fan of the old terrible Terminator movies. And the newer, still terrible ones. 

**Week Nine: Prototypes**
what type of prototype is example 2, and why?
1. Example 2 is a prototype that focuses on the look and feel of the game. It's very interactive and focused on the interaction of the player and game, but doesn't lend to or explore a final version of the game. It was testing the UI.
what type of prototype is example 10, and why?
2. It's also a look-and-feel prototype, but role was explored as well; the pizza box was carried as if it were a laptop, performing the role of a laptop to the best of its capability, but mostly the pizza box was used to test the weight, feel, shape, and sharp edges (look and feel) of the computer.
what kind of prototype are you making for the final project, and why?
3. I think we're going for a majorly look-and-feel prototype for the final. This is because Mario games are all about look and feel. That's the biggest function. The movement, jumping, collecting, and interaction with the space is almost 100% look and feel. If jumping as Mario didn't feel good, it wouldn't be as popular as it was, and it wouldn't be an iconic Mario game.

**Week Ten: Progress on Final**
I'm feeling alright about my progress. Unfortunately, my computer completely conked last week, so I've got to redownload Unity, Maya, and Rider on my new one and get our project back into my system. Luckily, I pushed and committed all of my changes before said conking. SO there's that. 

Other than getting the programs back, this week I have to figure out the health system. I have it... partly working? It animates down when you lose health, but I can't figure out how to animate it back up because I forgot the steps that Connor told me to do. Other than that, I have to start worrying about the UI art-pass, because that potentially means changing the code from UI text to switching sprites and I have no idea how to do that. Maybe I can make a M64 font so I don't have to do that for lives, coins, and stars. But I'll definitely have to do it for health either way.

**Week Eleven: Devlog Update**

I COMPLETELY FORGOT TO UPDATE MY DEVLOG. AAAAAAGH.

I have about two hours total per week outside of class to work on things. :) So that's fun. Otherwise, though, I'm getting more and more familiar with Maya as time goes on, which is wonderful because it means modeling is coming quicker and easier every time I do it. I've got the big "C"-shaped platform done as well as the Space Needle-shaped thing that turned out to be more complicated than I thought. Actually making the UVs look really low-res has proved to be a huge challenge, and will become even more of one when I have to figure out the skybox inevitably... other than that, it's just a lot of UV painting which is super easy and 3d modeling, which is also getting easier. So I can utilize those 2 hours per week pretty well, fortunately.

**Week Thirteen: Devlog Update**
1) I'm starting to feel more and more stressed out about this project. The models are coming along nicely and we're actually almost there on that – Maya comes really easy to me, it's fun to play around in – but the TEXTURES. THERE ARE SO MANY TEXTURES TO DO. Adding in the fact that I can't do any work on Mondays and Wednesdays, have limited time on Tuesdays and weekends, as well as an outside art job that I'm doing for money, I'm starting to feel a little pressed for time. Still really, really proud of my Space Needle model, though, it looks just like the game which is fantastic. Hopefully I'll be able to utilize in-class time to make up for the lack of time I have out of class and crank out textures faster. Despite it all, I'm pretty optimistic about how well this project is coming together. I'm confident in my art ability and even if I end up having to pull an all-nighter somewhere along the line, I think the textures will continue to look as accurate to the game as the Space Needle one is. Also, I'm really, really happy to be learning so much about Maya and UV texturing. Since I want to go into game art and writing as primary focuses, it pays to learn how to 3D model and how to texture models properly!

2) When Nick was trying to put the level together, he was having problems with the Mario death and health script I'd made. When he put it on Mario, he started to move weirdly and disjointedly. I remembered that the script comments said to take out the placeholder movement script but I'd forgotten to tell Nick that as well, so I reminded him. Once he commented out the movement stuff, Mario moved perfectly fine. 

**Week Fourteen: Devlog Update**

1) The skybox was a hefty task. I had a rip from the game to use as a reference, but I didn't realize until later that it was in a different format than Unity's skyboxes use. So I had to go back in and splice it into the 6 -sided Unity format, then figure out which ones were the front, sides, back, etc. Then I learned that you can't look up or down, so I didn't have to make a top or bottom skybox, which was nice, but replicating the stalactites and stalagmites turned out to be a lot harder than I thought they'd be. In the end, though, it's all properly low-res and my roommate couldn't tell the difference between mine and the rip. Hell yeah.

2) I didn't realize that there wouldn't be a SM64 UI font up online to replace the UI font with. I found that out yesterday, when we talked about replacing the font rather than recreating it, and at the moment I have no idea what to do except maybe make a custom font with the game assets and hope for the best.