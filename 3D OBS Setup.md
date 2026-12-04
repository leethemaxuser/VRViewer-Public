# Streaming in 3D with VRViewer and OBS

This guide covers configuring VRViewer and OBS Studio to capture and stream stereoscopic 3D content.

## 1. Configure VRViewer

Before opening OBS, configure the VRViewer presentation.

1. **Calibrate stereo offset**
   - Open VRViewer.
   - Navigate to **Stereo Offset → Calibration** and follow the calibration process to align the left-eye and right-eye images.

2. **Edit the presentation**
   - Open the presentation settings.
   - Adjust **Crop and Scale** to frame the desired image.
   - Set **Presentation Display** to **Present** and **Mode** to **SBS**.
   - Hide the menu by clicking in the window.

3. **Set presentation resolution**
   - Set the presentation resolution to the desired resolution for each eye.
   - Record the width and height; these values will be used when configuring the OBS canvas.

4. **Verify application refresh rate**
   - Confirm that the application is running at the intended refresh rate.
   - Make sure the refresh rate is appropriate for the planned stream or recording frame rate.

## 2. Configure OBS Studio

### Set the OBS canvas resolution

1. Open OBS Studio.
2. Navigate to **Settings → Video**.
3. Set **Base (Canvas) Resolution** to twice the VRViewer presentation width and twice the presentation height.

   For example, if the VRViewer presentation per eye is 1920 × 1080:

   - Canvas width: 1920 × 2 = 3840
   - Canvas height: 1080 × 2 = 2160
   - OBS canvas: **3840 × 2160**
   
> VRViewer's presentation and OBS capture use this doubled canvas arrangement. The source is intentionally stretched vertically to fill the canvas.

4. Set **Output (Scaled) Resolution** to the desired output resolution.
5. Set the OBS frame rate to match the intended output frame rate.

> Keep the full canvas resolution when the goal is to preserve the complete 3D presentation. Reducing the output resolution can reduce the amount of detail retained.

### Add VRViewer as a Game Capture Source

1. Add a new Game Capture source to your scene.
2. Position the source at the top-left corner of the canvas (X: 0, Y: 0).
3. Resize the source vertically to fill the canvas.  
    - The resulting image will appear stretched; this is expected.

## 3. Recording in 3D (Optional)

To have a recorded video recognized as stereoscopic 3D, the video needs appropriate stereo signaling in addition to the side-by-side image layout.

### Option A: Configure x264 in OBS

If using the x264 encoder:

1. Open **Settings → Output**.
2. Set Output Mode to **Advanced**.
3. Locate the x264 encoder's custom options field.
4. Add:

   `frame-packing=3`

This signals a side-by-side stereoscopic layout in the H.264 video stream. The left-eye image is on the left and the right-eye image is on the right. Player support for this signaling varies.

> Note: The `frame-packing=3` option is specific to the x264 encoder. Other encoders may not support this option.

### Option B: Add stereo metadata after recording

You can also add stereo layout metadata to an existing recording using FFmpeg without re-encoding the video.

Example:

```bash
ffmpeg -i input.mp4 -c copy -metadata:s:v:0 stereo_mode=left_right output_3d.mkv
```

This identifies the video as side-by-side 3D through container metadata. Player support for this metadata varies.

### Streaming in 3D

3D streaming is not consistently supported by streaming platforms. The video can still be streamed in side-by-side format, but the platform or playback application may not recognize it as stereoscopic content automatically.

Some stereoscopic players allow you to manually force SBS playback to view the stream in 3D.

Examples:
- Bigscreen Beta
- Meta Quest Browser

These players can be used to view side-by-side content in 3D when the appropriate playback mode is selected.

## 4. Test the output

Before starting a full stream or recording:

1. Start a short test capture.
2. Play the recording using a compatible 3D playback method.
3. Verify that both eyes display correctly.
4. Confirm that the stereo depth and alignment are correct.
5. Check for dropped frames, stuttering, or synchronization problems.
6. Confirm the playback application recognizes the video as SBS 3D, or manually enable SBS playback if necessary.

## 5. Troubleshooting

| Symptom | What to check |
|---|---|
| 3D image looks incorrect | Recheck VRViewer stereo offset calibration |
| Image appears stretched | Verify OBS canvas and output resolutions |
| Image is cropped | Verify source positioning and canvas dimensions |
| Motion looks choppy | Compare application refresh rate with OBS frame rate |
| Recording does not display in 3D | Verify recording format and frame-packing requirements |

---
