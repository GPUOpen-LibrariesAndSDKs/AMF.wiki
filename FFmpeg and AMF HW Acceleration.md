#### Advanced Micro Devices

# AMF HW Acceleration in FFmpeg

#### Usage Guide

---

### Disclaimer

The information presented in this document is for informational purposes only and may contain technical inaccuracies, omissions, and typographical errors. The information contained herein is subject to change and may be rendered inaccurate for many reasons, including but not limited to product and roadmap changes, component and motherboard version changes, new model and/or product releases, product differences between differing manufacturers, software changes, BIOS flashes, firmware upgrades, or the like. Any computer system has risks of security vulnerabilities that cannot be completely prevented or mitigated. AMD assumes no obligation to update or otherwise correct or revise this information. However, AMD reserves the right to revise this information and to make changes from time to time to the content hereof without obligation of AMD to notify any person of such revisions or changes. THIS INFORMATION IS PROVIDED ‘AS IS.” AMD MAKES NO REPRESENTATIONS OR WARRANTIES WITH RESPECT TO THE CONTENTS HEREOF AND ASSUMES NO RESPONSIBILITY FOR ANY INACCURACIES, ERRORS, OR OMISSIONS THAT MAY APPEAR IN THIS INFORMATION. AMD SPECIFICALLY DISCLAIMS ANY IMPLIED WARRANTIES OF NON-INFRINGEMENT, MERCHANTABILITY, OR FITNESS FOR ANY PARTICULAR PURPOSE. IN NO EVENT WILL AMD BE LIABLE TO ANY PERSON FOR ANY RELIANCE, DIRECT, INDIRECT, SPECIAL, OR OTHER CONSEQUENTIAL DAMAGES ARISING FROM THE USE OF ANY INFORMATION CONTAINED HEREIN, EVEN IF AMD IS EXPRESSLY ADVISED OF THE POSSIBILITY OF SUCH DAMAGES.

AMD, the AMD Arrow logo, and combinations thereof are trademarks of Advanced Micro Devices, Inc. Other product names used in this publication are for identification purposes only and may be trademarks of their respective companies.

© 2026 Advanced Micro Devices, Inc. All rights reserved.

---

### Copyright Notice

© 2026 Advanced Micro Devices, Inc. All rights reserved

Notice Regarding Standards.  AMD does not provide a license or sublicense to any Intellectual Property Rights relating to any standards, including but not limited to any audio and/or video codec technologies such as MPEG-2, MPEG-4; AVC/H.264; HEVC/H.265; AV1; AAC decode/FFMPEG; AAC encode/FFMPEG; VC-1; and MP3 (collectively, the “Media Technologies”). For clarity, you will pay any royalties due for such third party technologies, which may include the Media Technologies that are owed as a result of AMD providing the Software to you.

### MIT license

Copyright (c) 2026 Advanced Micro Devices, Inc. All rights reserved.

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.  IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Hardware Decode](#2-hardware-decode)
   - [2.1 Hardware decoding via DX9](#21-hardware-decoding-via-dx9)
   - [2.2 Hardware decoding via DX11](#22-hardware-decoding-via-dx11)
   - [2.3 Hardware decoding via AMF](#23-hardware-decoding-via-amf)
3. [Hardware Encode](#3-hardware-encode)
   - [3.1 Selecting AMD GPU device](#31-selecting-amd-gpu-device)
4. [Transcode](#4-transcode)
   - [4.1 Hardware Decode and Hardware Encode](#41-hardware-decode-and-hardware-encode)
   - [4.2 Native AMF Hardware Pipeline](#42-native-amf-hardware-pipeline)
     - [Smart Access Video](#smart-access-video)
   - [4.3 Software Decode and Hardware Encode](#43-software-decode-and-hardware-encode)
   - [4.4 Transcode with Scaling](#44-transcode-with-scaling)
5. [Filters](#5-filters)
   - [5.1 Screen Capture (vsrc_amf)](#51-screen-capture-vsrc_amf)
     - [Capture Modes](#capture-modes)
     - [Frame Duplication](#frame-duplication)
   - [5.2 Video Processing (vpp_amf)](#52-video-processing-vpp_amf)
     - [5.2.1 Scaling](#521-scaling)
     - [5.2.2 HDR and SDR color workflows](#522-hdr-and-sdr-color-workflows)
       - [5.2.2.1 HDR and SDR color conversion](#5221-hdr-and-sdr-color-conversion)
       - [5.2.2.2 HDR metadata handling](#5222-hdr-metadata-handling)
   - [5.3 Super Resolution Upscaling (sr_amf)](#53-super-resolution-upscaling-sr_amf)
6. [Benchmark Testing and Profiling](#6-benchmark-testing-and-profiling)


## 1 Introduction

The Advanced Media Framework (AMF) SDK provides developers with easy access to AMD GPUs for multimedia processing.

AMF is effectively supported by FFmpeg to significantly speed up video encoding, decoding, and transcoding via AMD GPUs.

The following user guide shows how to use the FFmpeg command line to efficiently use the AMD hardware acceleration for video decoding, encoding, transcoding and processing.


## 2 Hardware Decode

AMF supports hardware decoding via DirectX in FFmpeg. Currently AMF supports DX9 and DX11 in FFmpeg.

### 2.1 Hardware decoding via DX9

```
ffmpeg -hwaccel dxva2 -i input.mkv output.yuv
```

**Note:** Currently AMD hardware doesn’t support **AV1 elementary stream decoding via DX9**. So, this command line is not applicable for AV1 bitstream as input.

### 2.2 Hardware decoding via DX11

```
ffmpeg -hwaccel d3d11va -i input.mkv output.yuv
```

In the above command line, “input.mkv” is only an example. The AMD hardware accelerated decoder supports most widely used containers and video elementary stream types. The following table lists detailed information about the widely used containers and video elementary streams which the AMD hardware accelerated decoder supports.

Table 1: Containers and video elementary streams supported by the AMD hardware accelerated **decoder**


| Format						    | Filename Extension    | H.264/AVC | H.265/HEVC    | AV1   |
| :-------------------------------- | :-------------------- | :-------- | :------------ | :---- |
| Matroska						    | .mkv		            | Y	        | Y			    | Y     |
| MPEG-4 Part 14 (MP4)              | .mp4	                | Y	        | Y			    | Y     |
| Audio Video Interleave (AVI)      | .avi		            | Y	        | N        	    | Y     |
| Material Exchange Format (MXF)    | .mxf		            | Y         | n/a			| n/a   |
| MPEG transport stream (TS)        | .ts		            | Y	        | Y			    | N     |
| 3GPP (3GP)                        | .3gp		            | Y	        | n/a			| n/a   |
| Flash Video (FLV)					| .flv		            | Y			| n/a			| n/a   |
| WebM                              | .webm                 | n/a       | n/a           | Y     |
| Advanced Systems Format (ASF)		| .asf .wmv             | Y			| Y			    | Y     |
| QuickTime File Format (QTFF)      | .mov                  | Y         | Y             | n/a   |


Y: Hardware accelerated decoder supports this input

N: Hardware accelerated decoder doesn’t support this input

n/a: This input is not applicable in specification

### 2.3 Hardware decoding via AMF

FFmpeg also supports hardware decoding using the native AMF hardware acceleration path.

```
ffmpeg -hwaccel amf -i input.mp4 -c:v h264 output.yuv
```

For a fully hardware (AMF) transcoding pipeline, see section 4.2 (Native AMF Hardware Pipeline).


## 3 Hardware Encode

Currently AMF encoder supports H.264/AVC, H.265/HEVC, AV1 encoder. FFmpeg uses `_amf` as the postfix for the AMF encoder names. The command lines shown below may use `h264_amf`, and should be replaced by `hevc_amf` for H.265/HEVC encoder and `av1_amf` for AV1 encoder.

```
ffmpeg -s 1920x1080 -pix_fmt yuv420p -i input.yuv -c:v h264_amf output.mp4

ffmpeg -s 1920x1080 -pix_fmt yuv420p -i input.yuv -c:v hevc_amf output.mp4

ffmpeg -s 1920x1080 -pix_fmt yuv420p -i input.yuv -c:v av1_amf output.mp4
```

In the above command line, “output.mp4” is only an example. The AMD hardware accelerated encoder supports most widely used container and video elementary stream types. The following table lists the detail information about the widely used containers and video elementary streams which the AMD hardware accelerated encoder supports.

Table 2: Containers and video elementary streams supported by the AMD hardware accelerated **encoder**

| Format						    | Filename Extension    | H.264/AVC | H.265/HEVC    | AV1   |
| :-------------------------------- | :-------------------- | :-------- | :------------ | :---- |
| Matroska						    | .mkv		            | Y	        | Y			    | Y     |
| MPEG-4 Part 14 (MP4)              | .mp4	                | Y	        | Y			    | Y     |
| Audio Video Interleave (AVI)      | .avi		            | Y	        | Y        	    | Y     |
| Material Exchange Format (MXF)    | .mxf		            | Y         | n/a			| n/a   |
| MPEG transport stream (TS)        | .ts		            | Y	        | Y			    | Y     |
| 3GPP (3GP)                        | .3gp		            | Y	        | n/a			| n/a   |
| Flash Video (FLV)					| .flv		            | Y			| n/a			| n/a   |
| WebM                              | .webm                 | n/a       | n/a           | Y     |
| Advanced Systems Format (ASF)		| .asf .wmv             | Y			| Y			    | Y     |
| QuickTime File Format (QTFF)      | .mov                  | Y         | Y             | n/a   |

Y: Hardware accelerated encoder supports this output

n/a: This output is not applicable in specification

### 3.1 Selecting AMD GPU device

On systems with multiple AMD GPUs, a specific device can be selected using hardware device initialization options.

Example:

```
ffmpeg -init_hw_device d3d11va=dx11:1 -init_hw_device amf=amf@dx11 -filter_hw_device amf -i input.mp4 -vf "vpp_amf=1280:720" -c:v h264_amf -y output.mp4
```

Note:
* This method is currently available on Windows only
* AMF is not supported on macOS
* AMF initialization via Vulkan is not currently supported on Linux

## 4 Transcode

There are multiple methods for transcoding in FFmpeg, depending on whether decoding and encoding are performed in software or using hardware acceleration.


### 4.1 Hardware Decode and Hardware Encode

Example (use DX9 hardware decoder):

```
ffmpeg -hwaccel dxva2 -hwaccel_output_format dxva2_vld -i input.mkv -c:v av1_amf output.mp4
```

**Note:** Currently AMD hardware doesn’t support **AV1 elementary stream decoding via DX9**. So, this command line is not applicable for AV1 bitstream as input.

Example (use DX11 hardware decoder):

```
ffmpeg -hwaccel d3d11va -hwaccel_output_format d3d11 -i input.mkv -c:v hevc_amf output.mp4
```

The parameter `hwaccel_output_format` will specify the raw data (YUV) format after decoding. 

To avoid raw data copy between GPU memory and system memory, use `-hwaccel_output_format dxva2_vld` when using DX9 and use `-hwaccel_output_format d3d11` when using DX11. This will improve transcoding speed greatly. **This is the best setting we recommend for transcoding.**

When **using AV1 as the source elementary stream type**, with hardware acceleration, additional support for hardware surfaces is required in the **transcoding case**. This is achieved by adding the `extra_hw_frames` parameter.

Example:

```
ffmpeg -hwaccel dxva2 -hwaccel_output_format dxva2_vld -extra_hw_frames 10 -i input_av1_source.mkv -c:v av1_amf output.mp4

ffmpeg -hwaccel d3d11va -hwaccel_output_format d3d11 -extra_hw_frames 10 -i input_av1_source.mkv -c:v hevc_amf output.mp4
```

### 4.2 Native AMF Hardware Pipeline

FFmpeg also supports a native AMF hardware acceleration pipeline where both decoding and encoding are performed using AMF surfaces.

This mode does not rely on DXVA2 or D3D11 and enables a full zero-copy AMF → AMF pipeline. It is available on supported platforms, including Linux and Windows.

Example:

```
ffmpeg -hwaccel amf -hwaccel_output_format amf -i input.mkv -c:v hevc_amf output.mkv
```

`-hwaccel_output_format amf` has a practical effect only when the decoded frames are consumed by AMF-aware components (such as AMF filters or AMF encoders).
When a software encoder is used, the frames are automatically downloaded to system memory and the hardware output format does not provide any benefit.

Notes:
* Decoded frames are kept as AMF hardware surfaces and passed directly to the AMF encoder.
* No GPU ↔ system memory copies are performed.
* Supported codecs depend on GPU generation and driver support.
* Not all AMD GPUs support AV1 hardware decoding.

#### Smart Access Video

AMF supports Smart Access Video, which allows decoding and encoding workloads to be distributed across more than one VCN instance within a single AMF hardware pipeline.

This can be achieved, for example, by using an integrated GPU (APU) together with a discrete GPU, or on GPUs that provide multiple VCN instances.

When enabled in such configurations, this feature can improve transcoding performance by up to 30% on supported hardware.

Smart Access Video is supported on:
* AMD Ryzen 5000 series and newer APUs together with AMD Radeon RX 6000 series and newer GPUs
* AMD Radeon GPUs with support for multiple VCN instances

To enable Smart Access Video, the AMF hardware pipeline must be used for both input and output.

Example:

```
ffmpeg -hwaccel amf -hwaccel_output_format amf -i input.mp4 -c:v hevc_amf -smart_access_video 1 output.mp4
```

Notes:
* Smart Access Video is an AMF encoder option.
* The feature requires compatible CPU and GPU combinations.
* Performance gains depend on workload and hardware configuration.

### 4.3 Software Decode and Hardware Encode

Use the CPU to decode the input bitstream, and the GPU to encode the output stream.

```
ffmpeg -i input.mkv -c:v av1_amf output.mp4
```

The default software decoder corresponding to the elementary video stream will be used as the decoder.

### 4.4 Transcode with Scaling

Scaling is a very common operation in transcoding. It is done through video filter in FFmpeg.

**1.	Hardware decode and hardware encode with scaling**

```
ffmpeg -hwaccel dxva2 -i input.mkv  -vf scale=1280x720 -c:v h264_amf output.mp4

ffmpeg -hwaccel d3d11va -i input.mkv  -vf scale=1280x720 -c:v h264_amf output.mp4
```

If filter parameters are used in transcoding, users can’t set `hwaccel_output_format` parameters. In fact, the filter processing is finished in the CPU in the above example.

**Note:** Currently AMD hardware doesn’t support **AV1 elementary stream decoding via DX9**. So, this command line with parameter “-hwaccel dxva2” is not applicable for AV1 bitstream as input.

**2.	Software decode and hardware encode with scaling**

In the following command line, both decoding and scaling are done via the CPU, and encoding is done via the GPU. 

```
ffmpeg -i input.mkv -vf scale=1280x720 -c:v h264_amf output.mp4
```


## 5 Filters

FFmpeg provides AMF-based video filters that operate on AMF hardware frames and integrate into the AMF hardware pipeline.

### 5.1 Screen Capture (vsrc_amf)

FFmpeg supports screen capture using the AMF hardware pipeline via the `vsrc_amf` video source filter. The captured frames are produced
as AMF hardware frames and can be passed directly to AMF encoders without copying through system memory.

Example:

```
ffmpeg -y -filter_complex "vsrc_amf=framerate=120:capture_mode=keep_framerate" -c:v hevc_amf output_grab.mp4
```

Notes:
* The `vsrc_amf` filter produces AMF hardware frames.
* To avoid frame drops, ensure that the AMF hardware frames pool is sufficiently large.
* If the hardware frames pool is insufficient, increase the `extra_hw_frames` parameter in `filter_complex`.

#### Capture Modes

The `vsrc_amf` filter supports multiple screen capture modes that control how frames are acquired and timed.

The following table shows how FFmpeg `capture_mode` values map to the AMF Display Capture API modes:

| FFmpeg `capture_mode` | AMF Display Capture API Mode                  |
|-----------------------|-----------------------------------------------|
| keep_framerate        | `AMF_DISPLAYCAPTURE_MODE_KEEP_FRAMERATE`      |
| wait_for_present      | `AMF_DISPLAYCAPTURE_MODE_WAIT_FOR_PRESENT`    |
| get_current           | `AMF_DISPLAYCAPTURE_MODE_GET_CURRENT_SURFACE` |

See the AMF Display Capture API documentation for detailed behavioral and timing semantics of each mode.

* keep_framerate (default)

This is the default and recommended mode. The filter internally paces frame delivery and attempts to maintain the requested framerate specified via the `framerate` option.

For most users, this mode provides the expected FFmpeg behavior and is suitable for typical screen recording use cases.

* wait_for_present

In this mode, the filter waits for screen presentation events (e.g. DWM or full-screen application present calls). The user-specified `framerate` value is ignored.

The effective output framerate depends on the presentation timing of the captured content. This mode follows the behavior of the underlying AMF screen capture API.

* get_current

This mode immediately returns the most recently visible surface without waiting for presentation events or enforcing timing.

No internal frame pacing is performed. It is assumed that the caller handles timing and synchronization externally.

This mode is primarily intended for advanced or library use cases where minimal latency and direct access to the current visible surface are required, and is generally less suitable for typical FFmpeg command-line usage.

#### Frame Duplication

The FFmpeg AMF screen capture component may duplicate frames ('duplicate_output' parameter) to maintain a stable output stream when the screen content does not change or when presentation events are irregular.

This behavior is enabled by default in FFmpeg and is suitable for typical screen recording use cases, ensuring smooth output timing.

By design, the AMF screen capture component itself provides only a single frame representing the currently visible screen. Frame duplication is therefore required on the FFmpeg side to support pipelining and continuous frame delivery in the FFmpeg application.

For low-latency capture and encode scenarios, especially when FFmpeg is used as a library and the caller performs its own timing and synchronization, frame duplication can be disabled to reduce latency.

Disabling frame duplication is an advanced use case and may result in variable frame delivery if the presentation timing is irregular.

### 5.2 Video Processing (vpp_amf)

`vpp_amf` is an AMF-based video processing filter that performs scaling (resize) and color-related conversions, including colorspace, transfer characteristics, and color primaries.

Options (high level):
* `w`, `h`: output dimensions (same expressions as `scale`)
* `scale_type`: scaling algorithm (`bilinear` (default), `bicubic`)
* `format`: output pixel format (defaults to input)
* `force_original_aspect_ratio`, `force_divisible_by`, `reset_sar`:
  same behavior as the corresponding `scale` filter options

#### 5.2.1 Scaling

The output width and height options work in the same way as for the `scale` filter.

Example:

```
ffmpeg -hwaccel amf -hwaccel_output_format amf -i input.mp4 -vf "vpp_amf=1280:720:format=yuv420p" -c:v hevc_amf output.mp4
```

#### 5.2.2 HDR and SDR color workflows

`vpp_amf` can also be used for color conversion workflows, including conversions between HDR and SDR signaling, by configuring input and output color profile, transfer characteristics, color primaries, and color range.

Additional options:
* `color_profile`: Select the output color profile.
  Supported values include `bt601`, `bt709`, `bt2020`.
* `in_color_range`, `out_color_range`: Override input and output color range.
  Supported values:
  - `studio`: studio/restricted/MPEG range
  - `full`: full/JPEG range
* `in_primaries`, `out_primaries`: Specify input and output color primaries.
  Supported values include `bt709`, `bt470m`, `bt470bg`, `smpte170m`, `smpte240m`, `film`, `bt2020`, `smpte428`, `smpte431`, `smpte432`, `jedec-p22`.
* `in_trc`, `out_trc`: Specify input and output transfer characteristics.
  Supported values include `bt709`, `gamma22`, `gamma28`, `smpte170m`, `smpte240m`, `linear`, `log`, `log-sqrt`, `iec61966-2-4`, `bt1361-ecg`, `iec61966-2-1`, `bt2020-10`, `bt2020-12`, `smpte2084`, `smpte428`, `arib-std-b67`.

##### 5.2.2.1 HDR and SDR color conversion

Typical examples include conversions between BT.2020/PQ and BT.709-based SDR output.

Example (HDR BT.2020/PQ to SDR BT.709):

```
ffmpeg -hwaccel amf -hwaccel_output_format amf -i input_hdr.mp4 -vf "vpp_amf=color_profile=bt709:out_primaries=bt709:out_trc=bt709:out_color_range=studio" -c:v hevc_amf output_sdr.mp4
```

The `in_*` parameters can be used to override or specify input color properties when they are missing or incorrect in the source stream.

Example (explicit input and output configuration):

```
ffmpeg -hwaccel amf -hwaccel_output_format amf -i input.mp4 -vf "vpp_amf=color_profile=bt709:in_primaries=bt2020:in_trc=smpte2084:out_primaries=bt709:out_trc=bt709:out_color_range=studio" -c:v hevc_amf output_sdr.mp4
```

##### 5.2.2.2 HDR metadata handling

HDR metadata can be preserved from the input when present, or overridden explicitly using global options.

Global options:
* `mastering_display`: Set SMPTE ST 2086 mastering display metadata (format: `G(x,y)B(x,y)R(x,y)WP(x,y)L(max,min)`).
* `content_light`: Set MaxCLL and MaxFALL values (format: `max_cll,max_fall`).

Example:

```
ffmpeg -hwaccel amf -hwaccel_output_format amf -i input_hdr.mp4 -mastering_display "G(13250,23460)B(7500,3000)R(34000,16000)WP(15635,16450)L(11000000,40)" -content_light "1100,400" -vf "vpp_amf=color_profile=bt2020:out_primaries=bt2020:out_trc=smpte2084" -c:v hevc_amf output_hdr.mp4
```

### 5.3 Super Resolution Upscaling (sr_amf)

`sr_amf` is an AMF-based upscaling (size increasing) video filter. It provides both traditional scaling and AMF Super Resolution algorithms for higher quality upscaling on supported AMD hardware.
The output width/height options work the same way as the `scale` filter.

Options (high level):
* `w`, `h`: output dimensions (same expressions as `scale`)
* `algorithm`: scaling algorithm (`bilinear`, `bicubic`, `point`, `sr1-0` (default), `sr1-1`)
* `sharpness`: sharpening amount, range [0.0, 2.0]
* `format`: output pixel format (defaults to input)
* `keep-ratio`: keep aspect ratio when output aspect differs
* `fill`: fill the area outside the region of interest

Examples:

* Scale input to 720p, keeping aspect ratio and ensuring yuv420p output:

```
ffmpeg -hwaccel amf -hwaccel_output_format amf -i input.mp4 -vf "sr_amf=-2:720:format=yuv420p" -c:v hevc_amf output.mp4
```

* Upscale to 4K using Super Resolution algorithm SR1.1:

```
ffmpeg -hwaccel amf -hwaccel_output_format amf -i input.mp4 -vf "sr_amf=4096:2160:algorithm=sr1-1" -c:v hevc_amf output.mp4
```


## 6 Benchmark Testing and Profiling

When the encoder and decoder work on a specific device, their performances are determined by several factors, such as CPU performance, GPU performance, memory performance, and disk read/write speed. The following command lines are used for benchmark testing. By avoiding writing raw data to the disk, users can test the performance of encoders and decoders more accurately.

To run the decoding benchmark, use the following command:

```
ffmpeg -hwaccel dxva2 -hwaccel_output_format dxva2_vld -i input.mkv -f null - -benchmark

ffmpeg -hwaccel d3d11va -hwaccel_output_format d3d11 -i input.mkv -f null - -benchmark
```

To run the encoding benchmark, use the following command:

```
ffmpeg -s 1920x1080 -pix_fmt yuv420p -i input.yuv -c:v av1_amf output.mp4 -benchmark
```

To run the transcoding benchmark, use the following command:

```
ffmpeg -hwaccel d3d11va -hwaccel_output_format d3d11 -i input.mkv -c:v hevc_amf output.mp4 -benchmark
```