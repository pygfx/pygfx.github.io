# Wrapping up 2026

<!-- DATE: 2026-12-29 -->
<!-- AUTHOR: Almar -->

In 2026, rendercanvas improved its notebook backends and got a streaming http backend, wgpu-py prepared for Pyodide and compute, and Pygfx got more rendering features.

<!-- END_SUMMARY -->

This document describes what we've accomplished for each library in the stack. 
We're very grateful to the sponsors that helped make this work possible.

> For next year, we're low on funding and could use the help of existing and new sponsors. 
> If your company or research group relies on PyGfx, wgpu-py, or rendercanvas, please consider chipping in. 
> Every contribution, big or small, goes directly toward development time; any help we get keeps our momentum going.
> If you are interested, please get in touch.


<br>


## Rendercanvas

Rendercanvas had a busy year, going from v2.6.0 to v3.1.2 in eleven releases. It got several new backends as well as improvements to stability and performance.

<center>
    <img src='cube_http.png' alt='Cube example over http' style='width: 40%' />
</center>

### Notebooks and browser 

We started a new project called *renderview*, that defines the event specification (formerly part of the jupyter_rfb project), and implements that spec in JavaScript; a module to be re-used in our browser-based backends, as well as in other projects like Vispy.

The new *anywidget backend* supports notebooks including Marimo. It replaces the *jupyter backend* (which was based on jupyter_rfb). As part of this work, all browser-based backends gained opt-in support for title, minimization, and closing.

The new *http backend* provides a canvas rendered server-side, streamed to any browser. It uses the same streaming mechanics as the notebook backends, but implemented over a raw WebSocket. The streaming also saw a baseline performance improvement (avoiding data-copies, more efficient compression), and allows for more performance boosts (by lowering the target resolution or compression).

### Terminal backend

The new *terminal backend* can display a canvas right in the terminal. This is fun, but also useful in case you're SSH-ing into a render server.

### Getting pixels on screen more sensibly

We reworked how rendercanvas chooses between presenting to the screen directly or producing a bitmap. The bitmap present path became asynchronous, which made it much faster, and the selection logic became smarter (considering both backend and context preferences). Notably, Qt and wx now default to the bitmap method, sidestepping a class of problems.

### Loop refactoring

The internal implementation for handling the various loop backends was refactored into a simpler system, which prevents dangling references and allows canceling a `loop.call_later()`.

### Zoom

One can now zoom the canvas as a whole using `canvas.set_zoom()`, increasing/decreasing the size of all things that have a size expressed in logical pixels (e.g. text, lines, points).

<br>


## wgpu-py

The wgpu-py library saw 6 releases in 2026. We did not add a lot of new features, but focused on strengthening the base, and supporting Pyodide and compute.

<center>
    <img src='wgpu_autocomplete.png' alt='Autocomplete in an IDE with wgpu' style='width: 80%' />
</center>

### Keeping up with upstream

A part of the work in 2026 was keeping up with new releases of wgpu-native. These came with new features such as `immediates` (formerly called push-constants), as well as a few native-only features.

### Cancellable draws

The `context.get_current_texture()` method now raises a `DrawCancelled` error when no texture can be obtained (e.g. when a window is occluded), letting downstream code (i.e. rendercanvas) skip the frame cleanly, which saves energy on idle or hidden windows.

### Shared devices

To do GPU compute on rendered output or to render compute results, without looping via the CPU, we need a clear way for different components within an application to share the same wgpu device. This was added as `get_default_device()`. By using `preconfigure_default_device()` each component can configure the device and request features before the device is created. PyGfx has adopted this workflow.

### Pyodide and code generation

A PR was developed that fully implements Pyodide support. But we realized that to implement it cleanly, we needed some profound changes to the code-generation. This refactoring of the codegen, which also solves a few other issues and prepares for future improvements, was finished near the end of the year.

### Improved typing and docs

As part of the code-generation refactoring, the typing was much improved. We also made sure that everything is documented, from every field in the enums to every argument in the methods. These changes make navigating the online documentation more pleasant, plus it improves the developer experience when using a tool with some form of 'intellisense' and/or type checker.


<br>

## PyGfx

PyGfx itself saw 3 releases with fixes and added features.

<center>
    <img src='pygfx_stencil.png' alt='A PyGfx example demonstrating rendering an outline using the stencil buffer' style='width: 60%' />
</center>

### Rendering features

PyGfx gained support for stencil buffers, physically based bloom, and the `KHR_draco_mesh_compression` and `KHR_materials_pbrSpecularGlossiness` glTF extensions. Post-processing gained normal reconstruction. We also added opt-in support for float16 and float32 internal color buffers, to support HDR and scientific-accuracy use cases.

### Nonlinear transformations

Nonlinear transformations are important to scientific applications to support e.g. log, polar, and maps. The foundation for this was laid with `WorldObject.nonlinear_transform`, along with map-projection examples.

### Pyodide

Several fixes and improvements were made in preparation for supporting Pyodide once wgpu-py is ready.


<br>

## Other

I (Almar) wrote a paper on the novel Antialiasing method that we use in PyGfx (called DDAA), which got accepted for publication in [JCGT](http://jcgt.org). At the time of writing it's not published yet, but you can check out the pre-print [here](https://almarklein.org/Klein2027Antialiasing-3.pdf).

We've adopted a new release flow in all PyGfx packages: for each release, we prepare a PR that bumps the version number *and* adds release notes. Once merged, the publishing to Pypi and Github is automatic. We built a small tool to streamline this flow called [alver](https://github.com/almarklein/alver). As a result, each project now has a `CHANGELOG.md` and the Github releases simply mirror it.


<br>
---


## Outlook for 2027

Building further, these are the (high-level) priorities for next year (in no particular order). 
The below is planned work, not promised work. How far we get on this roadmap depends on the funding we receive.

### Improving events

We plan to improve the `renderview` event spec, by more precisely defining its behavior, and by improving proper support for touch devices as well as keyboard input. That way, we can iron out some of the more subtle differences between the different backends, and better support remote backends on tablets and phones.

We also plan to upgrade the event dictionaries to (small) objects, which makes them easier to work with, and is simply better supported in IDE's and type checkers. This should make it easier to create interactive applications.

Currently, PyGfx turns rendercanvas' events into its own event objects. We want to undo that, so that PyGfx events are just like rendercanvas events. This will also make things more modular and give more control.

### Image-based tests and emulating interactivity

All our libraries, as well as downsteam libraries and applications, would benefit from a simple-to-use framework for tests that do comparisons of rendered images and emulate interactions.

### Pyodide

We expect to wrap up Pyodide support for wgpu-py early in 2027. PyGfx should follow soon after.

### Improving GPU Compute

We want to stimulate the use of GPU compute via wgpu-py in the (scientific) Python ecosystem, by creating more tooling, reusable shader components, documentation, and examples.


### Further improvements to streaming

The streaming backends of rendercanvas (notebook and http) can be further improved by making use of specialized encoders. Ideas include doing encoding on the GPU and/or using diff images or video codecs.


### New wgpu backend

With the new code-generation in place, we plan to create a new backend that wraps wgpu directly, bypassing wgpu-native. This new backend will likely be based on PyO3 and will replace the current cffi wrapper for wgpu-native. The advantage is that we don't rely on wgpu-native (which lacks maintainers), and can support (native-only) features easily, most notably the ability to share objects from native GPU APIs, which should make it possible to e.g. render PyTorch results without copying to RAM. It will also be faster.

### Clearer API boundaries for wgpu

The native-only features open up advanced use-cases on the desktop, but any code that uses them becomes unusable on Pyodide. To deal with this, we want to make such features very explicit, most likely by giving such functions and arguments a clear `_ext` suffix. The new codegen was already designed with this in mind.

### More support for nonlinear transform in PyGfx

Improved support and examples for logarithmic and polar plots.


<br>
## Changelogs

For more details, see the changelogs of the packages of interest:

* Rendercanvas' [CHANGELOG.md](https://github.com/pygfx/rendercanvas/blob/main/CHANGELOG.md)
* wgpu-py's [CHANGELOG.md](https://github.com/pygfx/wgpu-py/blob/main/CHANGELOG.md)
* PyGfx's [CHANGELOG.md](https://github.com/pygfx/pygfx/blob/main/CHANGELOG.md)
