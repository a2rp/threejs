# Three.js Notes

A detailed, beginner-friendly study course for building interactive 3D experiences on the web with Three.js. The course starts with the browser graphics mental model, builds practical scenes, and progresses through assets, interaction, animation, shaders, performance, accessibility, WebXR, testing, and production projects.

The notes are organized as 46 short chapters. Each chapter is intended to explain a concept in plain language, show practical examples, give exercises and a challenge, and include suggested answers so learners can check their understanding while still trying the work first.

## Who this course is for

This course is for people who know the basics of HTML, CSS, and JavaScript and want to create 3D content for a website. Prior experience with 3D software or graphics programming is not required. A little comfort with vectors and functions helps, but the early chapters introduce the important terms before using them.

## What you will learn

- Set up a modern JavaScript project and understand scenes, cameras, renderers, meshes, and transforms.
- Build geometry, choose materials and lights, work with textures and color, and create responsive canvas output.
- Animate objects, load models and fonts, add controls, and react to pointer, touch, and keyboard input.
- Create custom geometry, particles, render targets, post-processing effects, and shaders.
- Build larger scenes with instancing, profile performance, release GPU resources, and use workers where appropriate.
- Design accessible interfaces around a 3D canvas, explore WebXR, integrate optional physics, test projects, and deploy them safely.

## How to study

1. Read chapters in order the first time; later, use the contents table as a reference.
2. Type examples into your own project instead of only copying them. Change one value at a time and predict what will happen.
3. Attempt exercises and challenges before reading their answers. Answers are examples of good reasoning, not the only possible implementation.
4. Check the official Three.js documentation when a package version, browser, or addon behaves differently from the notes. Three.js changes over time, so keep the installed package and examples aligned.
5. Build the capstone with small, testable steps. Use synthetic or public sample assets and never publish private images or credentials.

## Project setup

Chapter 002 walks through setting up a JavaScript project and loading Three.js as an ES module. The examples are designed to be run from a local development server or a project build tool; opening module-based files directly with a `file://` URL may fail because browsers restrict module and asset loading.

The course favors modern ES modules and the official `three` package. Addons are imported from the matching Three.js release. Before using an API, confirm its current signature in the official documentation and in the version installed in your project.

## Course contents and progress

| Chapter | Topic | Status |
|---:|---|:---:|
| 001 | [3D, the Web, and Graphics Foundations](notes/001-3d-web-and-graphics-foundations.md) | Complete |
| 002 | [Project Setup and ES Modules](notes/002-project-setup-and-es-modules.md) | Complete |
| 003 | [Your First Three.js Scene](notes/003-your-first-threejs-scene.md) | Complete |
| 004 | [Coordinate Systems and Transforms](notes/004-coordinate-systems-and-transforms.md) | Complete |
| 005 | [Scene Graph, Groups, and Object3D](notes/005-scenegraph-groups-and-object3d.md) | Complete |
| 006 | [Cameras: Perspective and Orthographic](notes/006-cameras-perspective-and-orthographic.md) | Complete |
| 007 | [WebGLRenderer, Canvas, and Resizing](notes/007-webglrenderer-canvas-and-resizing.md) | Complete |
| 008 | [Built-in Geometries and Meshes](notes/008-built-in-geometries-and-meshes.md) | Complete |
| 009 | [BufferGeometry and Attributes](notes/009-buffergeometry-and-attributes.md) | Complete |
| 010 | [Materials and Surface Properties](notes/010-materials-and-surface-properties.md) | Complete |
| 011 | [Color Management and Color Spaces](notes/011-color-management-and-color-spaces.md) | Complete |
| 012 | [Lights and Realistic Shading](notes/012-lights-and-realistic-shading.md) | Complete |
| 013 | [Textures, UVs, and Samplers](notes/013-textures-uvs-and-samplers.md) | Complete |
| 014 | [Animation Loop and Time](notes/014-animation-loop-and-time.md) | Complete |
| 015 | [AnimationMixer and Keyframes](notes/015-animation-mixer-and-keyframes.md) | Complete |
| 016 | [Controls and Camera Navigation](notes/016-controls-and-camera-navigation.md) | Complete |
| 017 | [Loading Assets and Progress](notes/017-loading-assets-and-progress.md) | Complete |
| 018 | [glTF Models and Animations](notes/018-gltf-models-and-animations.md) | Complete |
| 019 | [Environments, Backgrounds, and Skyboxes](notes/019-environments-backgrounds-and-skyboxes.md) | Complete |
| 020 | [Shadows and Shadow Mapping](notes/020-shadows-and-shadow-mapping.md) | Complete |
| 021 | [Text and Fonts](notes/021-text-and-fonts.md) | Complete |
| 022 | [Lines, Points, and Particles](notes/022-lines-points-and-particles.md) | Complete |
| 023 | [Custom Geometry](notes/023-custom-geometry.md) | Complete |
| 024 | [Raycasting and Object Picking](notes/024-raycasting-and-object-picking.md) | Complete |
| 025 | [Mouse, Touch, and Keyboard Interaction](notes/025-mouse-touch-and-keyboard-interaction.md) | Complete |
| 026 | [HTML Overlays and 3D Alignment](notes/026-html-overlays-and-3d-alignment.md) | Complete |
| 027 | [Rendering on Demand and Multiple Scenes](notes/027-rendering-on-demand-and-multiple-scenes.md) | Complete |
| 028 | [Fog, Transparency, and Material Order](notes/028-fog-transparency-and-material-order.md) | Complete |
| 029 | [Render Targets and Textures from Scenes](notes/029-render-targets-and-textures-from-scenes.md) | Complete |
| 030 | [Post-Processing and EffectComposer](notes/030-post-processing-and-effect-composer.md) | Complete |
| 031 | [Shader Fundamentals and ShaderMaterial](notes/031-shader-fundamentals-and-shadermaterial.md) | Complete |
| 032 | [Procedural Effects and Custom Shaders](notes/032-procedural-effects-and-custom-shaders.md) | Complete |
| 033 | [Instancing and Many Objects](notes/033-instancing-and-many-objects.md) | Complete |
| 034 | [Performance, Profiling, and Disposal](notes/034-performance-profiling-and-disposal.md) | Complete |
| 035 | [Workers and OffscreenCanvas](notes/035-workers-and-offscreencanvas.md) | Complete |
| 036 | [Morph Targets and Skeletal Animation](notes/036-morph-targets-and-skeletal-animation.md) | Complete |
| 037 | [Color Grading, Tone Mapping, and Output](notes/037-color-grading-tone-mapping-and-output.md) | Complete |
| 038 | [Accessible and Responsive 3D Experiences](notes/038-accessible-responsive-3d-experiences.md) | Complete |
| 039 | [WebXR and VR](notes/039-webxr-and-vr.md) | Complete |
| 040 | [Physics and Collision Integration](notes/040-physics-and-collision-integration.md) | Complete |
| 041 | [Debugging, Context Loss, and Browser Support](notes/041-debugging-context-loss-and-browser-support.md) | Complete |
| 042 | [TypeScript, Frameworks, and Project Architecture](notes/042-typescript-frameworks-and-project-architecture.md) | Complete |
| 043 | [Security, Assets, and Deployment](notes/043-security-assets-and-deployment.md) | Complete |
| 044 | [Testing and Visual Regression](notes/044-testing-and-visual-regression.md) | Complete |
| 045 | [Capstone: Interactive 3D Experience](notes/045-capstone-interactive-3d-experience.md) | Complete |
| 046 | [Glossary, Reference, and Further Learning](notes/046-glossary-reference-and-further-learning.md) | Complete |

## Course boundaries

Three.js is a rendering library, not a complete game engine. Physics, specialized authoring workflows, and framework-specific abstractions are introduced as integrations, not as built-in Three.js features. WebGPU, renderer internals, advanced physically based rendering, and production-scale asset pipelines may need additional study beyond this beginner-to-intermediate course.

## References and version notes

- [Official Three.js Manual](https://threejs.org/manual/)
- [Three.js API documentation](https://threejs.org/docs/)
- [Three.js examples](https://threejs.org/examples/)
- [Three.js repository and release history](https://github.com/mrdoob/three.js)

Use the official manual, API documentation, and examples as the source of truth for current behavior. The code in these notes should be checked against the package release used by your project.

## License

These notes are released under the MIT License. See [LICENSE](LICENSE).
