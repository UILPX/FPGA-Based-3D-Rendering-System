# FPGA 3D Renderer

**Xiuping Liu · Independent final project · UIUC ECE 385 · Spring 2025**

I built a keyboard-controlled 3D renderer on an FPGA. MicroBlaze firmware rotates the model and converts triangles into horizontal spans. My SystemVerilog pipeline interpolates each span, decides which surface is visible at each pixel, and writes the result for HDMI display.

| Textured cube on the display | Color-striped cube on the display |
| :---: | :---: |
| ![FPGA output showing the ECE 385 texture across visible cube faces](docs/images/textured-cube.jpg) | ![FPGA output showing colored stripes across the projected cube faces](docs/images/striped-cube.jpg) |

Both images are original hardware results from page 18 of my [final report](docs/UIUC%20ECE%20385%20Final%20Report.pdf).

## What I designed and implemented

| Contribution | Design decision | Implementation |
| --- | --- | --- |
| **3D vertex transforms** | I accumulated keyboard rotations in a normalized quaternion, converted it to a rotation matrix, and transformed all eight cube vertices. Orthographic projection produced screen coordinates and a 7-bit depth for rasterization. | [Quaternion math and frame loop](sw/firmware/main.c#L217-L370) |
| **Per-pixel occlusion** | I interpolated depth across each span and compared it with the stored depth at the same pixel. A smaller depth enables the color and depth writes, so a nearer face hides a farther one where their projections overlap. | [Depth comparator](https://github.com/UILPX/UIUC_ECE385_SP25/blob/2e82a824809c5464e5081ade5d08a8732ead77db/Final_Project/Final_Project.srcs/sources_1/imports/385Final.srcs/sources_1/new/rasterizer.sv#L111-L119) · [Write enables in the GPU](https://github.com/UILPX/UIUC_ECE385_SP25/blob/2e82a824809c5464e5081ade5d08a8732ead77db/Final_Project/Final_Project.srcs/sources_1/imports/385Final.srcs/sources_1/new/gpu_top.sv#L184-L239) |
| **Custom command and memory interfaces** | I packed one span into two 32-bit data words carried over AXI4-Lite. On the GPU side, I aligned the candidate pixel’s palette index, depth and memory addresses so one depth decision gates the writes. | [Span packing](sw/firmware/main.c#L174-L204) · [AXI register writes](sw/firmware/gpu_axi_lite.c) · [Pixel write path](https://github.com/UILPX/UIUC_ECE385_SP25/blob/2e82a824809c5464e5081ade5d08a8732ead77db/Final_Project/Final_Project.srcs/sources_1/imports/385Final.srcs/sources_1/new/gpu_top.sv#L184-L239) |

## Follow one triangle

The demo draws a cube as twelve triangles. The CPU walks each triangle’s edges to find the left and right endpoints for each screen row. It sends their coordinates, texture coordinates and depths once per span. The FPGA generates the intervening pixels, tests visibility in block RAM and writes palette indices to the drawing buffer while the display reads the other buffer.

[Pipeline and command format](docs/rendering-pipeline.md) · [Software rasterizer](sw/firmware/rasteriser.c) · [Framebuffer addressing](https://github.com/UILPX/UIUC_ECE385_SP25/blob/2e82a824809c5464e5081ade5d08a8732ead77db/Final_Project/Final_Project.srcs/sources_1/imports/385Final.srcs/sources_1/new/addr_controller.sv)

## Results and limits

My initial design tested twelve triangles in parallel and exceeded the board’s logic budget. Moving vertex processing and span preparation to software left the FPGA responsible for the per-pixel work. The final report lists **3,696 LUTs, 2,666 flip-flops and 3 DSP blocks**. During bring-up I traced dropped scanlines to commands arriving before the GPU was ready. The report also records residual clipping at some orientations.

The [report](docs/UIUC%20ECE%20385%20Final%20Report.pdf) includes the Vivado diagrams, module descriptions, utilization table and display captures. This showcase contains selected firmware, interface RTL, HDMI support, constraints and a testbench. The links to individual GPU modules open the matching [course project sources](https://github.com/UILPX/UIUC_ECE385_SP25/tree/2e82a824809c5464e5081ade5d08a8732ead77db/Final_Project/Final_Project.srcs/sources_1/imports/385Final.srcs/sources_1/new); rebuilding the board image also requires the Vivado project and generated IP.

[License](LICENSE)
