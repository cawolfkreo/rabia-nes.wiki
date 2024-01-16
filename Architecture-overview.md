# Description
Here are some notes on how the architecture for the emulator works (or is going to work), at least on a surface level.

## Graphics using the GPU
The NES uses a special chip called the [PPU](https://www.nesdev.org/wiki/PPU#Hardware_behaviors) to process the graphics of the console. This chip takes the color palettes, background tiles info, sprites, etc. and outputs what is [essentially an analog signal called composite](https://www.nesdev.org/wiki/PPU_pinout#Composite_Video_Output) to be displayed on the television. At the time, TVs only used composite and because of this, the output of the PPU had to target the only "standard" signal TVs used. Nowadays, computers, cellphones, consoles, etc. Use digital signals, buffers and a lot of other techniques that do not resemble the analog signal that the PPU used to output. Which means this makes our emulator task a bit easier to do. In fact, it is possible to do PPU emulation without directly using the GPU and just running everything on the CPU (plus ~39 years of CPU improvements help by giving everyone a cpu with multi-cores, threads and cache more than capable for emulating the entire console). In fact, there are even [NES emulators written in Javascript](https://github.com/takahirox/nes-js), which is a single threaded language, running on a browser and displaying the image using a simple `<canvas>` element. That is definitely neat and would simplify the emulation by a lot. But if we want to include [shaders or other techniques that need to run on a GPU](https://youtu.be/hLkuCar5Byk?feature=shared), it would be more powerful if we emulate the PPU in such a way that it outputs some digital information that would be processed and passed to the GPU, a long with any other job or task we require the GPU to run.

![Emulator - GPU summary](https://github.com/cawolfkreo/rabia-nes/assets/11929473/86c5344a-9506-4755-9b33-a98547c50f1e)

It's easy to simply have our PPU emulator output digital information like a buffer with the different sprites of the frame using RGB values and their positions or even a simple buffer with the basic frame, but making our PPU handle full GPU calls, shaders, etc. Wouldn't be ideal. We just want to add some post-processing steps here, like having a [CRT shader](https://www.youtube.com/watch?v=hLkuCar5Byk) or any other effect we want. 

### GPU
a

### PPU
There is no ["single color palette" for the NES](https://www.nesdev.org/wiki/PPU_palettes#Palettes) and there could be different shades a color could use for any of the NES

### WGPU
### Egui
### Window
### Eframe