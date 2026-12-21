# CS-330: Computational Graphics and Visualization

This repository contains my final project for CS-330, including the **3D Scene ZIP folder** (a 3D OpenGL recreation of my home office desk setup) and the **Design Decisions document**.

## How do I approach designing software?
Working on this project helped me build practical design skills in breaking complex, real-world objects down into basic geometric primitives—such as combining boxes, cylinders, half-spheres, and a torus to build a desk, monitor, mechanical keyboard, mouse, wooden coaster, and beverage can. My design process started with mapping out the scene's proportions and coordinate layout before writing code, then layering in seamless textures, custom Phong materials, and balanced lighting. Moving forward, I will apply this same top-down approach in future software projects by planning modular components and visual hierarchy upfront rather than trying to fix structural issues late in development.

## How do I approach developing programs?
A major development strategy I adopted during this project was modularizing my OpenGL code into dedicated rendering functions (such as `RenderDesk()` and `RenderCan()`) instead of keeping everything inside one massive `RenderScene()` method. Iteration was essential throughout the build—for example, I refined the beverage can's shoulder and rim geometry over multiple passes and adjusted my lighting setup to combine an overhead directional light with two soft point lights to eliminate harsh tabletop hotspots. Across the milestones, my coding approach evolved from simply getting basic shapes on screen to writing clean, maintainable C++ code that integrates camera navigation, textures, and lighting into a cohesive scene.

## How can computer science help me in reaching my goals?
Computational graphics and visualization gave me a much stronger grasp of 3D coordinate math, rendering pipelines, and structured C++ development, which directly supports my educational pathway as I complete my Bachelor of Science in Computer Science with a concentration in Project Management. Professionally, these skills translate well beyond game development into software engineering, data analytics, and technical project management—especially for scoping interactive data visualizations, simulations, or digital twins of supply chain and warehouse workflows.
