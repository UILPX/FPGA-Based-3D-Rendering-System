# From model vertices to HDMI pixels

[Back to the project and hardware results](../README.md)

## Geometry and visibility

1. **Rotate and project.** A keyboard rotation produces a quaternion increment. Firmware composes and normalizes the orientation, converts it to a 3 × 3 matrix, and rotates the model vertices. It maps X and Y to the screen and encodes Z for the depth calculation. [Frame loop](../sw/firmware/main.c#L340-L370)
2. **Make spans.** The software rasterizer sorts each triangle’s vertices by screen Y, walks the two edges, and clips the horizontal endpoints. It interpolates texture coordinates and depth at the clipped endpoints. [Triangle rasterizer](../sw/firmware/rasteriser.c)
3. **Resolve overlap.** The hardware interpolates the texture coordinates and Z across the span. For each candidate pixel, the comparator tests `z_in < z_buf_in`. A passing pixel updates the depth buffer and its color index in the drawing buffer. For equal depths, the strict comparison preserves the existing pixel. [ALU and comparator](https://github.com/UILPX/UIUC_ECE385_SP25/blob/2e82a824809c5464e5081ade5d08a8732ead77db/Final_Project/Final_Project.srcs/sources_1/imports/385Final.srcs/sources_1/new/rasterizer.sv) · [BRAM connections](https://github.com/UILPX/UIUC_ECE385_SP25/blob/2e82a824809c5464e5081ade5d08a8732ead77db/Final_Project/Final_Project.srcs/sources_1/imports/385Final.srcs/sources_1/new/gpu_top.sv#L184-L239)

## CPU-to-GPU span format

I kept the standard AXI4-Lite bus and defined the application-level payload. Each command describes a horizontal span by its endpoints. The bit positions below are local to each 32-bit register.

| Offset | Fields in the written word |
| --- | --- |
| `0x00` | `[27:20] Y` · `[19:15] U0` · `[14:10] U1` · `[9:5] V0` · `[4:0] V1` |
| `0x04` | `[31:23] X0` · `[22:14] X1` · `[13:7] Z0` · `[6:0] Z1` |
| `0x08` | Control/status: firmware polls `DONE` (mask `0x8`), writes both payload words, then issues `RUN` (`0x1`). It sends `FRAME_DONE` (`0x2`) after the last triangle. |

For example, the firmware’s line test uses Y = 70, X = 73…160, U = 0…15, V = 0…15 and Z = 16…16. All pixels in that span have the same depth. The CPU supplies the endpoints and the GPU interpolates between them. [Packing and line test](../sw/firmware/main.c#L174-L215) · [Driver register map](../sw/firmware/gpu_axi_lite.h) · [AXI slave](../rtl/gpu_core/hdmi_text_controller_v1_0_AXI.sv#L152-L154)

## GPU-to-memory interface

The memory path carries a **4-bit palette index** with a **7-bit candidate depth**, a framebuffer address and a depth-buffer address. I pipelined these signals together so each comparison controls the write for the corresponding pixel. The palette expands the stored index for display. The address controller selects separate drawing and display banks. [Pixel pipeline registers](https://github.com/UILPX/UIUC_ECE385_SP25/blob/2e82a824809c5464e5081ade5d08a8732ead77db/Final_Project/Final_Project.srcs/sources_1/imports/385Final.srcs/sources_1/new/rasterizer.sv#L122-L161) · [Buffer selection](https://github.com/UILPX/UIUC_ECE385_SP25/blob/2e82a824809c5464e5081ade5d08a8732ead77db/Final_Project/Final_Project.srcs/sources_1/imports/385Final.srcs/sources_1/new/addr_controller.sv) · [Final report, pp. 5–10](UIUC%20ECE%20385%20Final%20Report.pdf)
