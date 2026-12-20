# CS 330 Computational Graphics and Visualization Portfolio

This repository holds my final project for CS 330 at SNHU, a 3D scene of a wizard's desk set up for a three-card tarot reading.

## Files

- 3D Scene ZIP folder (attached as a GitHub Release because it is over GitHub's 25 MB upload limit): [# CS330-3D-Scene](https://github.com/aaronmsceviour-byte/CS330-3D-Scene/releases/tag/v1.0)
- Design Decisions document: my explanation of the development choices, navigation, and custom functions

## How to run the scene

1. Download the ZIP from the release link above and extract it.
2. Open the folder Projects, then 7-1_FinalProjectMilestones.
3. Double-click 7-1_FinalProjectMilestones.exe.

To rebuild it, open the .sln file in that folder with Visual Studio 2022. The ZIP includes the course template folders the project depends on.

Controls:
- W and S move forward and back; A and D move left and right; Q and E move up and down
- Move the mouse to look around, and scroll the wheel to change movement speed
- O switches to a top-down orthographic view, and P goes back to perspective
- Esc closes the window

## Reflection

### How do I approach designing software?

This project taught me to plan before I build. In Milestone One, I broke the scene into basic shapes, mapped a layout, and decided what each object would be made from. That plan made the final build much easier. I also learned to build complex objects from several simple shapes inside reusable functions, like RenderCrystal, RenderCandle, and RenderTarotCard. Each takes a position, size, and rotation, so I could reuse it. I started with a story, a past, present, and future tarot spread, and let it decide what belonged in the scene. In future work I can use the same process: start with a clear goal, break it into small parts, and design each part so it can be reused.

### How do I approach developing programs?

I developed the scene one piece at a time: object placement, then spacing, lighting, textures, and navigation. After each step, I ran it and fixed what I saw before moving on. Iteration mattered a lot. I spread the objects out when the scene felt crowded, turned the crystals so their points showed, rebuilt the flame to look more dynamic, and fixed the tarot deck, where one texture wrapped around every face and left visible stitching. I solved that by drawing the card art on a flat plane on top and using a paper texture on the sides. Early on I mostly followed examples. By the end, I was writing my own functions, reading the console output to check my textures, and testing each change before building on it.

### How can computer science help me in reaching my goals?

I want to work in AI and machine learning engineering. The vectors, matrices, and transformations behind 3D graphics are the same linear algebra that underlies a lot of machine learning, so this course gave me practice with math I will keep using. Thinking about how a GPU draws a scene also helps me understand how models train. For school, graphics skills open the door to courses in simulation, game development, and data visualization. Professionally, I can use them to visualize data and model outputs, like point clouds or embeddings, and to explain technical results clearly. The habits I built here—planning, testing in small steps, and fixing one problem at a time—will help in any engineering job.
