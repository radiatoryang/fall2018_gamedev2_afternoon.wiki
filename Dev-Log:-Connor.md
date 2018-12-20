Sup.

# Dev Log 14: "Devlog cont'd cont'd cont'd cont'd"

> Talk about one task you completed, and how long it took -- it probably took longer than you predicted... Why? Was anything surprisingly difficult or tricky?

This is late, but better late than never? Definitely modeling and rigging Mario. Making Mario wasn't hard, it was more tedious than anything, since I was using the actual model open in another Maya window as reference, it was less about getting shapes to look how I wanted, but more me getting Maya to cooperate, especially when it came to rigging. The amount of times I re-rigged Mario is absurd, and that just was for the initial animation test! But I'll honest, some shapes really stumped me. For example, I was stuck on Mario's gloves since I couldn't figure out what the starting shape would be, and tried to macgyver it with a circle with low subdivisions and a cube, but in the end, it ended up being a cube I subdivided and extruded, with the vertices tweaked manually. Biggest time-sink, definitely.

> Talk about a mistake you made or a misunderstanding you had about the project... When did you realize it, and how did you resolve it?

And what do you know, it's back to Mario model. This time it's how I set the rig up. So me, not knowing how traditional rigs work, initially made Mario's chest joint the parent joint to every other joint in the rig. And only _after_ making several animations and exporting to Unity did I figure out that you're supposed to make the hip the parent joint. So I went back into Maya, the sweet, naive person I once was, thinking I could just make the hip joint the parent in the hierarchy. I was wrong, obviously. This created a cascade of failures throughout the model, with Mario's entire lower body stretched super far below everything else, forcing me to manually go through the timeline and manually edit each key frame to fix the mistake.

:,^)

# Dev Log 13: "Devlog cont'd cont'd cont'd"

> Emotionally, how do you feel about the project right now? Are you depressed? Worried? Optimistic? Excited?... And why do you feel that way?

I'm excited! Really, I am. It's so immensely satisfying to see a project of this scope come tog ether so nicely. It's just such a great feeling to finally see your work coalescing into something you're proud of. For me, I'm definitely proud of my work doing the model for Mario, it's been my favorite part about the project. Just how much I'm learning alone is amazing, it's wild to think just how far I've come from the midterm, when I couldn't even rig a shitty human model. And, yeah, I've still got so much to learn and have so much room to grow, but just this little bit of growth has me breaking into a stupid grin every time I see Mario move.

> Talk about one specific problem that happened with the project, and how the group fixed it.

So this'll be brief cause I'm not 100% about the specifics, but in Mario 64, whenever the camera is rotated, Mario's rotation is altered as well, it's like whatever button press that sends Mario forward is relative to where the camera is. So I was gonna go about it by making so stupidly complicated system of if statements (which was a bad idea), and Nick was going to alter something in the camera script (which was also a bad idea), but it turned out Andrew solved the problem right then and there! It was real funny in class too, cause I thought it would be some complicated solution but no, it's like 1 or 2 lines of code! Pretty sure it's Vector3.pointTowards or something like that.

# Dev Log 12: "Devlog cont'd cont'd"

> How did code review go? did you learn / realize anything about any part of your project, or workflow?

It went... Fine. People just needed to work on commenting their code. And even though I commented mine, I need to improve my comments and make them better, so they're more readable for my team. We're pretty far out from the end though, that was surprising. I feel like that's for everyone though? We all have a lot of to work to do, but I'm excited to do it!

> Talk about one thing you are doing well

Mario model was so much fun to make, bit tedious though. I'm doing animation and rigging right now and that is frustrating :))))))
But it's still satisfying. Especially when viewing the timeline, that is just the best feeling.

> Talk about one thing you need to improve; how are you going to improve at it?

Need to get better at commenting my code, so I'll start commenting more stuff from now on, and making sure my script names aren't some obscure reference... Even if my team understands it ;)

# Dev Log 11: "Devlog cont'd"

Ayyy devlog update! So. I have gotten nothing done in regards to the camera. It's really something simple, I just need to modify the script so that the camera follows behind Mario at a fixed distance, independent from being a child.

Now what I actually accomplished. Made the model for Mario! It wasn't terribly bad, since I imported the actual model and based mine off it, recreated side-by-side in Maya. It looks a little off, and some verts are meshed a bit, but it looks almost the same! Real happy about that! I've got to work on rigging next, and it's animatable? I think? But yeah, everything is on track.

# Dev Log 10: "Thoughts on Super Mario 64"

Shigeru Miyamoto is an absolute madman.

To preface, I'm not sure if it was his decision or not, but I'm going to blame him anyways. So onto the rage. Why the hell is the camera in Super Mario 64 so ridiculously complicated? Not only does it have two SEPARATE view-ports, there's a hidden variable that dictates how far you can pan the camera around Mario, and that variable is different FOR EVERY LEVEL. Why!? Not only that, but each level has a different camera behavior that dictates how aggressive the camera is with slerping.

For example: in Peach's Castle (the hub-world), the camera constantly slerps to behind Mario, meaning you can only ever stand still with the camera behind Mario. However, in the level Bowser in the Dark Kingdom, the camera stays when you pan it, meaning you can look around Mario. Why is it like this?

# Dev Log 09: "What do Prototypes Prototype?"

> What type of prototype is example 2, and why?

Example 2 is a look-and-feel prototype. This is because the sofa (or chair) is fully-modeled, and intractable. The look-and-feel can be a drawing, but it's with a focus on how the interaction would be shaped.

> What type of prototype is example 10, and why?

Haha, the pizza box is definitely a role prototype.

> What kind of prototype are you making for the final project, and why?

Integration, the secret fourth kind. Although, to be frank, it's going to be a look-and-feel prototype.

# Dev Log 08: "PORTS TO OTHER PLATFORMS"

> Which of the ports do you like most? What does the book say about it?

I like the Unicode Perl port the most. It's the closest looking one to the original, but it still has it's own quirk. Even though unicode perl doesn't support PETSCII characters, the ones it *can* use are really similar, but not quite. It's distinct enough to have it's own flavor, but it's still 10PRINT at the same time.

> What is an "esolang"? What's the point of an esolang?

An esolang is an esoteric programming language, a computer programming language designed to experiment with weird ideas, to be hard to program in, or as a joke, rather than for practical use. The point is that there is no point. Esolangs are largely developed to be useless, by people with nothing better to do.

> In this list of esolangs, which is your favorite / which is most interesting to you? Why?

The only serious language in the list was Piet, developed by David Morgan-Mar. Piet is distinct from the rest, because even though the way to operate the language is extremely esoteric, it creates a unique output, compared to the other languages which are just esoteric and create nothing unique.

# Dev Log 07: "10PRINT"

> What is the difference between platform studies and critical code studies?

Platform studies focuses on the lower computational levels of programming (hardware system, operating system, virtual machines) on which code runs, while critical Code Studies (CCS) is the application of critical theory and hermeneutics to the interpretation of computer source code.

> In the “RND(1)” in 10PRINT, What does the “1” do?

"When RND is given any positive value (such as this 1) as an argument, it produces a number using the current seed. This means that when RND(1) is invoked immediately after startup, or before any other invocation of RND, it will always produce the same result: 0.185564016."
From this quote, we can figure out that 1 represents an integer that generates a seed that the code uses.

> What does the 10PRINT result resemble? How would you use it for a game?

It's maze-like, almost a zig-zag? The way it fills up the screen as it's being drawn could be used as some kind of level transition, or some kind of attack, like in the Mother series. Actually yeah, it looks real similar to the effect when PSI is used, as it's mostly geometric shapes and patterns. Wave form degenerate mapping.

# Dev Log 06: "Polycount"

https://polycount.com/discussion/45118/tell-me-how-badly-my-portfolio-sucks

> What kind of 3D asset did they make? What techniques did they use to make it?

This guy showed his portfolio, claiming that it sucked. That is not true. I dunno if it's attention-grabbing or whatever, but this guy makes some serious high-quality models (at least in my opinion). It's mostly RTS-styled models, think Starcraft 2 or something like that.
Going through this guy's resume, it looks like he's using both 3DS Max and Maya to create his models, and I'm guessing texturing in zBrush? I'm not sure how that program works, haha.

> What kind of feedback are they getting? What was the most important feedback?

Apparently people are lukewarm on the whole thing? I'm not sure why, I guess everyone is super talented apparently. The first comment posted really threw me for an emotional roller coaster.

"awwww man your portfolio sucks!...so bad...
,so bad my monitor had a hickie after looking at it.

honestly though, your strongest piece imo is the Metal gear solid box.
Keep working though! your stuff does have potential!!!
it looks to me you have a talent for props, Youv'e heard it before, and I'll say it too, the best way to get your first job is as a prop/environment production artist.

edit: your low poly military vehicles are great too!!"

At first I was upset that they'd be so mean, but they were just joking. And the advice they gave about getting a job seems legit. And any job advice is definitely welcome.

# Dev Log 05: "10 Things I Learned In One Year Of Keeping a Devlog"

> Which of those 10 things resonates with you? Why?

"This game is still exciting to me." That definitely resonated with me the most. It's really important to stay motivated about a project, to keep being excited by the same concept. I still am with my midterm, and I hope I still will be before I'm done with it. Being passionate about a project is a good way to keep working on it, to keep building momentum.

> Write a 100-150 word devlog entry about your midterm project.

Last night I started programming movement. It's not terribly hard (like the camera), but I wanted to do it a more structured way, setting up Serialized Fields and really commenting everything so I could reuse the script in the future. It still feels weird to comment though, that's something I'd hoped I would get used to. But it totally works, this morning I opened up my script and I had no freakin' idea what I was looking at, but my comments from the night before helped me make sense of it. Still irked about missing so much progress, but there's really nothing I can do at this point except focus even harder. So I guess it's back to work for me.

> What did you do last week?

Besides being struck with a real bad virus, I focused on getting the camera done and putting down the foundation for the rest of the game. I also started working on my Maya models, mainly the model of my younger self, which I'm super close to finishing! That's what I'm excited about the most for sure.

> What are you going to do next? do you have any concerns?

After I finish movement tonight, it's back to modelling for me. I think after I've set up my scene, I'll take a stab at coding out how I want the water to look. I can't use terrain, so maybe I'll use Inno's waves. As for concerns, I feel like I should have some, but I don't. I'm just excited!

> How do you feel about your progress so far?

I should be further along, since I was planning on hunkering down and working the three-day weekend. But I couldn't get a lick of work done, so I gotta play catch-up.

# Dev Log 04: "How to do a Game Jam"

> Which of Michael Brough's steps seem most important to you? Why?

In a practical sense, the third step Brough describes seems the most important. And unlike the rest of steps (which are mostly satirical), the third step is often one of the first steps that a game developer takes when creating a game from scratch.

> So... what is your midterm game concept? (2-3 sentences maximum)

My game concept is a recreation of a riptide I experienced when I was a little kid. I don't really remember what happened, just fuzzy bits, and I want to reflect that feel through the aesthetics of the game, like maybe have some sort of shader overlay? I'm still not sure how I'll go about it.

> What will happen in it? how big will your game world be? can you build all that?

The player controls younger me at the beach. You can walk around, but not very far. If the player approaches the water, I want it to start rising, eventually covering everything. And from there, I'm not sure. Maybe a mini-game of some kind?  BUT I DEFINITELY want the player to be able to look at a sandcastle and appreciate it. That's the most important.

> What will be hard to make? foresee any difficulties? what do you need to learn to do?

Heck yeah this is gonna be hard as hell. For starters, making a model of a human being is nuts already, but making it move? With bones? Wild. But I'm excited to try! There's also the models for the lifeguard station I remember, and background models for people and umbrellas. I definitely think modelling is the hardest part about this assignment. Definitely.

# Dev Log 03: "Messing Around in 3D Studio R4"

> Why do you think the user make renders at 2:22 and 3:18? Why do you think we don’t regularly make renders when working in Maya today?

To light the object. The first render is to view the model fully rendered, the second is to view the how it's lit after adding a light source to the scene. 

> Which functions / buttons from 3DS 4 are in Maya too? Name at least 3 similarities.
bonus: in Maya, the Lathe tool is called "Revolve"... here's a tutorial on how to use it: https://www.youtube.com/watch?v=JYTCtUn_WGc

What I immediately noticed was the 'Path' tool, and from there, the rest of the menu bears several similarities to Maya's own toolkit. Deform was the next overlapping tool, and of course, the move, rotate, and scale tools are basics in every 3D modelling program.

> What year is 3DS 4 from? Google / name two 3D games from that year.

3D Studio R4 ran on Windows 95, so I'm guessing 1995 is when the program was in use. For two games, Elder Scrolls Arena and Tekken both used Studio R4.

> Do you wish you were alive making 3D back then, or are you thankful you are learning 3D in 2018?

Oh god no, haha. If Maya is obtuse, Studio R4 looks frustrating in comparison, not to mention the lack of features. 

# Dev Log 02: "3D Graphics: Crash Course CS #27"

> Why do we rely on triangles instead of quads (squares) in 3D graphics?

"Simplicity. Three points in space unambiguously define a plane. If three points are given in a 3D space, a plane can be drawn through them, meaning there is only one single answer." This is a loose quote from the video, but this could mean that within a 3D space, since 3 coordinates are necessary to define a position, a triangle makes the most sense, being a shape with three defining points as well, something that isn't 100% guaranteed for shapes with more or less than 3.

> What’s the difference between Painter’s Algorithm vs Z-Buffer?

Painter's Algorithm: Render from the back to front. Z-Buffering: Draws from infinity to a lower value, and draws the lower value to the screen. But this technique can cause flickering when two objects have the same value.

> Look at a physical surface near you. What is it? If it were in a video game, what is its surface normal in Vector3? Why?

I'm looking at the table under my laptop, it's a white table, the same kind that we use in Room 830. Since the table is perpendicular to the ground, it's surface normal would be (0, 90f, 0). Now I'm not 100% sure about this, but I'm betting it's the aforementioned since the arrow would be drawn straight up at a right angle.

> Pick a part of the video where you thought either "wow that makes so much sense" or "wtf is that, why would you do that?"

Back-face culling is a little bit of both to be honest. I mean, I get it, it makes sense to cull vertices that aren't view-able by the player to save processing power. But at the same time, it seems wasteful somehow. Like there's still work put into the culled part of the objects, and I dunno, AAA industry games can probably afford the sacrifice but to me it just seems off.

# Dev Log 01: "The Door Problem"

> Which industry role(s) sound the best and/or worst to you?

My initial picks for 'best industry roles' easily went to FX Artist (love me some particle systems), Gameplay Programmer (so satisfying when stuff actually works), AI Programmer (AI is so cool), Level Designer (obvs), UI Designer (UI is so important! Big fact right there, yet so many games have a lame UI), and Combat Designer (interesting combat scenarios: easily in the top 10 ways I enjoy games).
As for the worst, easily Network Programmer. Oof. I've played many a game with shite netcode (looking at you FromSoftware), and it seems an absolute pain to work with. Dealing with so many moving parts, and the terminology! Stuff like client-side, server-side, packet routing, ugh, it just sounds boring.

> Which role(s) was surprising, boring, easy, hard, cheap, expensive, or ____?

So what struck me right off the bat was how _easy_ being a designer seemed in this scenario. Like writing a doc explaining what doors need to do? Buh.
Monetization designer being scummy as always, no surprises there, but it's funny how the author phrased it. "We could charge the player $.99 to open the door now, or wait 24 hours for it to open automatically," really gets right at the core of how freemium game design functions. Like, take any free-to-play game with In-App purchases on the iOS App Store right now, willing to bet it has the same model described by the author.
Haha, didn't mean to go off on freemium gaming there, but games that follow a pay-to-win model 100% deserved it.