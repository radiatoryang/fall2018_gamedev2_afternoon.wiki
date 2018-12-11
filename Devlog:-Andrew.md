## Week 14 Reflection
For the first half of working on the Super Mario 64 clone, I mostly worked on Mario's movement controller. I was working with Nick and I think it is taking much longer than we had expected. In a way, it probably won't be finished until close to the submission date. We ran into many unforeseen problem such as the player getting pushed into the ground every time he landed. This would result in a large and unwanted loss in speed. Another issue was moving up slopes. The only thing that decided whether or not Mario could scale a slope was its angle, but if he could it would be at full speed. With how we initially coded our movement, his walking velocity was purely horizontal, so when moving up slopes, he would travel extremely slow as a large part of his force would be used basically running into the slope. For all of these problems, we had basically realized a mistake we had made earlier in our code and had to slowly work around it or redo it.

## Week 13 Reflection
We have a little over a week to finish working on our clone of Super Mario 64. Although there is still quite a lot to do/fix, I'm not too worried. Our group has consistently been getting work done and progressing toward our final goal. I think from the beginning of the project, our scope was appropriate for the amount of time we had. So far, we haven't run into any huge problems. Most problems we have encountered would be solved by the next week.

Most of my time on this project was spent on the movement controller for Mario. One issue we ran into was that when Mario jumped into the air, when he landed, his collider would partially enter the floor due to the amount of velocity he had. This was a problem because it would cause Mario to greatly lose velocity horizontally as well since he had basically dug himself into a hole. This is probably not the most elegant fix, but we made our grounded raycast also dampen Mario's fall when he was close to the ground. This wouldn't happen too far from the ground, so from the player's normal perspective, you can barely tell his fall was being slowed down before impacting the ground.

## Week 10 Reflection
For the last two weeks we've mostly been focusing on coding the core features of the game/our level. I worked on some basic enemy behaviors and am now working with Nick on the player movement. Just devising how to replicate Mario's movement has been difficult and implementing it has proven to be even harder. However, I think the movement is one of the more challenging tasks in this assignment, so once we get it finished, a lot of our work will be done.

## "What Do Prototypes Prototype?"
Example 2 is a look-and-feel prototype that focused on the handle box interface. The primary function of this prototype was to get feedback on the handle box user interface that featured the different manipulations that one could perform on an object in their 3D space. Although it was interactive, it did not explore role or implementation much.

Example 10 was also a look-and-feel prototype as it prototyped on the weight, shape, and size of the product.

For our final project, we are creating an integration prototype as we will be prototyping all three design aspects of a prototype: role, look and feel, and implementation.

## 10PRINT CH. 25
My favorite port of the 10 Print line is the Unicode Perl port mostly because the unicode characters allow the lines to exactly touch unlike the slashes and backslashes that were used in most of the other ports. The book mentioned that the use of the unicode characters usually would return an error message, but by adding an exception statement, the program is able to run perfectly.

Esolangs are "programming language(s) designed to test the boundaries of computer programming language design." 

My favorite esolang is "Brainfuck" because of its minimalism. Also, since it uses only 8 distinct characters, it seems like an especially challenging language to design.

## 10PRINT CH. 10
"Platform studies conversely focuses on the lower computational levels, the platforms (hardware system, operating
system, virtual machines) on which code runs." On the other hand, "Critical Code Studies (CCS) is the application of critical theory and hermeneutics to the interpretation of computer source code ... CSS uses the source code as a means of entering into discussion about the technological object in its fullest context." CSS appears to be in many ways a cultural study of code. Platform studies focuses on the platforms that code is run on while critical code studies looks at the source code. Although they are different approaches, they are both mentioned as tools used in 10PRINT and appear to have similar goals.

The "1" in RND(1) provides a seed for the random function to use. This makes the "random" output of the function consistent every time. This is true for every instance afterwards as well.

The 10PRINT result resembles a maze, but there is no start, end, or solution. Something like it could be used to randomly generate a level, randomly placing different tiles or terrain to fill an entire map.

## Polycount 3D Art Showcase and Critiques

I looked through a number of threads and finally settled on this one: [https://polycount.com/discussion/204057/mecha-room-wip](https://polycount.com/discussion/204057/mecha-room-wip).

The project was a mecha room in which he used a piece of artwork as a reference. The final scene was a small workshop-like room with a mech in the middle, two characters, and an assortment of random objects throughout. The process that the artist used went as follows:
* Model room and all contents besides characters
* Creating UVs for room and all contents
* Blocking out textures
* Adding characters
* Tweaking textures and lighting

Most of the initial feedback was on the scale of the objects. Since the artist was converting a 2D artwork into a 3D environment, some of the objects appeared to have a different volume. I think the artist was aware that this kind of problem would arise, but the feedback should have helped him pinpoint the problems. Later on, one piece of feedback focused on the lighting and values used in the room. It explained that the reference artwork "framed" the mech in the center of the room with high values, but the 3D model did not. This problem was solved by increasing the values of the floor and character surrounding the center mech, so that it would appear as the main focus of the model. I think this was the most crucial piece of feedback as it really helped add a focal point to the render.

## "10 Things I Learned in One Year of Keeping a Devlog"

Two points in the devlog which go hand-in-hand and particularly resonated with me are: "My progress is more apparent to myself" and "This game is still exciting to me." For myself, when I am working on a large project of any kind, I often find myself comparing my current progress to the final goal. This can often be demoralizing from seeing how far that goal might be. By keeping a regular blog, you have an archive of all the progress you had made thus far. You can more easily visualize and remember how much work you've really put in. This ties into the last point in the article which explains how during development, many tasks may seem mundane, but as the developer any progress can be exciting. In your devlog, you can show off the importance of every change or addition you make. It is important to frequently motivate yourself to stay productive.

### My Progress So Far

I spent most of the last week figuring out the trajectories that were needed in my game. I ended up reviewing a few old topics such as projectile motion in physics, quadratic equations, and trigonometric functions. With this knowledge, I was able to solve many things for my game. Firstly, I was able to plot out the arc of each throw which I visualized using a line renderer. I was also able to calculate the point of contact to place a marker for the player to see. Lastly, this was used to calculate the initial velocity required to throw the ball at a specific location.

Since the game is top-down and the player will often want to focus their camera in different directions, I also made additions to the camera, allowing the player to pan the camera and zoom.

Next week I plan on focusing on the partner's actions. I would like the partner to follow an automatically generated path so the player has to accurately target the partner. Also, the partner's throw should be towards the player, but not directly at it. I will also begin creating 3D models in Maya for my game. I was planning on creating quite minimalist models with little detail.

So far, I think I'm making good progress. I feel like I've already gotten past the hardest part of making my game. I still have quite a few things to add, but it definitely seems manageable.

## "How to do a game jam"

I think the most important step is getting the feel of the controls right. I think the gameplay is the most important part of a game and the controls are the core of that system. It is important for a player to feel that the controls are natural and that the controller they are using is an extension of themselves. Without this seamless bridge, players will not be able to fully immerse themselves in a game. Additionally, if a game were to have great visuals but poor gameplay, you would constantly be enticing people but then letting them down. If the gameplay was poor, I'd rather no one be interested in my game.

My game is simply playing catch. The player controls their avatar while there is an AI character who you are playing with. The challenge in the game is to accurately throw the ball so the AI catches it along his set path and to catch the balls that he throws before they hit the ground.

The game will take place in an open area with certain obstacles. I plan for there to be levels or linearly increasing difficulty through adding more obstacles or requiring long distance throws/catches.

The hardest part to make will likely be perfecting the throw. The throw will be done with a click, hold, and release. I will need to find an ideal ratio between hold duration and power/angle. Additionally, I would like to create indicators that can predict the arch of the throw when it is charging. I will need to learn how to calculate the predicted landing location as well as generating a visual indicator automatically.

## "3D Studio R4"

I believe the user is making renders during the production process to check that his work is appearing properly. Maybe he is making sure the shape of his object or the lighting/shading is correct. For us, in Maya, we don't have to regularly do this as Maya provides a constant 3D preview of our work space.

From looking at the functions that are available in 3D Studio R4, many of them seem similar to what is available in Maya. These functions are likely conventions of 3D modelling that have been established. Most simply, the ability to move, rotate, and scale objects are available in both programs. Also, like in Maya, you can create a spotlight in 3D Studio R4 to illuminate a particular area of your scene. Lastly, the user created a camera that determined the perspective of his render.

3D Studio 4 was released in 1994, the same year that the original Warcraft game was released as well as Doom II.

From watching this video, I am glad that I am modelling with Maya now rather than older software. Maya seems much more intuitive to use and less tedious. 

## "3D Graphics: Crash Course"

In 3D graphics, models and their surfaces are created using many planes. Triangles are used in 3D graphics since 3 points is the perfect number of points to define a single plane. 2 points only define a line, while 4 or more points may yield more than one plane.

The painter's algorithm and Z-buffer are both processes for rendering 3D graphics. Painter's algorithm simply orders each object from farthest to closest, then begins filling in pixels starting with the furthest object. This ensures that the closest object is drawn last and always appears on top. Z-buffer instead assigns each pixel to an object before drawing anything. It will go through each pixel that composes an object and check whether that pixel will be covered by another object or if it should be shown.

The table that I am currently working on is flat and rectangular. If it were in a video game, its top surface would have a surface normal that goes positive on the y-axis. This is because the surface normal is perpendicular to its surface.

The one part of the video that really surprised me and made me think "this makes perfect sense" is when it explained why 3D surfaces are composed of triangles and not other shapes. I had expected a more complicated explanation, but after hearing the reasoning it almost seemed obvious.

## "The Door Problem"

After reading the mock quotes of the different possible roles at a big company, the role that seemed the best to me is the role of the concept artist. The concept artist's role is the most interesting to me as it appears to depend the least on the work of the other roles. Their work seems the most original as a result of being independent of others. The concept artist creates his own design for the door which the environment artist may ultimately use as a reference.

The most surprising role to me was the network programmer because of the quote that the writer decided to use to describe it. “Do all the players need to see the door open at the same time?” I hadn't really considered this as a possible question to ask. I assumed that if the door opened for one player, it would be most logical to open it for all other players as well. However, from a network programmer's perspective, if the door is not in the other players' vision, sending as little unnecessary information as possible would be the most ideal.