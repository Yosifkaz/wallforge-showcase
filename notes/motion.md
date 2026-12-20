[WallForge](../README.md) / Animation

# How do you get four hands to hold one lantern?

For Ramadan I wanted to see people in an Iraqi neighborhood getting ready together. In Baghdad they lift a lantern over the street. In Basra they raise a star by the river. Both run as interactive scenes inside WallForge.

![Neighbors in Baghdad and Basra turning winches and hanging lights.](../media/first-light.gif)

*First Light · ليالي رمضان · Eight seconds from the two scenes. The GIF is a recording for GitHub. In the app you can jump to a cue, greet a neighbor or call the kitten.*

The early versions bothered me. The hands barely looked like hands, and the characters slid when they walked. I wanted the neighbors to look like they were paying attention to each other. One person looks over, the other gives a little nod, and then they lower the lantern together. If both characters move at exactly the same time, it looks rehearsed. If one hand moves too soon, it looks like the lantern is floating.

![Three moments from Baghdad Lantern Lane showing the reach, the grip forming and the release.](../media/descent.jpg)

*Baghdad Lantern Lane at 21.6, 23.8 and 26.5 seconds. Watch the two hands closest to the center.*

## Starting with the handle

Try leaning forward while holding on to something. Your shoulder moves, your elbow bends and your hand stays where it is. That’s the movement I wanted here.

The winches on the ladders move the rail. Each hand has a place on that rail, so the animation starts with where the wrist needs to end up. It accounts for which way the character faces, how far they’re leaning and how much their body rises and falls as they step. Once the shoulder and wrist positions are known, the elbow can bend between them.

That also matters when you click a neighbor to say salaam. They can turn their head to acknowledge you while keeping their grip. A separate check catches poses where the target is too far away for the arm to reach.

The setup is specific to these characters. If I change the proportions of an arm or move the handles farther apart, I need to check the reach and timing again.

## When each person lets go

![The rail drops in stages. The two inner hands close first and open last. All four grips overlap for about 1.48 seconds.](../media/grip-timing.png)

*Baghdad at 16∶9 in WallForge 3.61. The orange line tracks the height of the rail above the ground. Each horizontal bar shows how long a hand stays fully closed.*

| Hand | First fully closed sample | Last fully closed sample |
| --- | ---: | ---: |
| Left inner | 23.33 s | 25.98 s |
| Right inner | 23.40 s | 26.05 s |
| Left outer | 23.73 s | 25.30 s |
| Right outer | 23.82 s | 25.38 s |

My favorite detail here is the release. All four hands stay closed together for about **1.48 seconds**. Then the outer hands open while the inner pair holds on for a little longer. That small delay helps sell the weight of the lantern. The chart measures finger timing, and the sense of weight comes from the animation.

## The seek test

Say I’m looking at the lantern at 24.95 seconds. I should see the same pose whether I let the whole story play, press **Lower**, or come back from **Release** one frame at a time.

The test sampled the 30-second story 60 times per second in both cities, across nine screen shapes. Then it jumped through those same times in a different order. It compared the positions of the rail, the top of the lantern, the wrists and feet, as well as each character’s position, lean and rise.

**All 32,400 comparisons matched.** That tells me the underlying poses are repeatable. It doesn’t tell me how a live click changes the scene or whether every pixel looks right.

## What I could only see in motion

One of the fireflies cleared the character’s wrist and still flew right across the sleeve. The test was looking at a point. The sleeve takes up space. The revised flight path keeps the firefly lower as it leaves the glass, then brings it up toward the open hand.

Walking needed a different check. When a character pushes off the ground, the heel is supposed to lift. The toe should stay put until the foot leaves the ground. Checking both ends of the shoe makes it easier to tell a natural step from a sliding foot.

[How the measurements work](verification.md) · [How WallForge runs on Windows](desktop.md)
