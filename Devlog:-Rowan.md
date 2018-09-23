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

