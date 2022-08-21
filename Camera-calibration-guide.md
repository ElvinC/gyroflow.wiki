# Warning: This is outdated information. Find the Gyroflow software here: https://github.com/gyroflow/gyroflow and the docs here: https://docs.gyroflow.xyz/

## Camera calibration

Accurate image stabilization requires the knowledge of distortions caused by the camera system, as well as the focal length and resolution of the footage. Gyroflow has a built-in calibration tool built on [OpenCV](https://opencv.org/) that is able to determine these parameters using a clip of a calibration target. The default target is a chessboard pattern with 9x6 corners. The target can be found [here](https://raw.githubusercontent.com/opencv/opencv/master/doc/pattern.png) or alternatively from `file->calibration target` in the Gyroflow calibrator utility.

### Getting calibration footage
1. Display the 9x6 calibration pattern on a flat computer monitor, preferably in full screen. You can also print it out if you're old school.
2. Select the desired camera settings to calibrate for. Most importantly the field of view/focal length and aspect ratio, if applicable. Framerate and resolution doesn't matter, only if the resolution changes the field of view. Too low shutter speed may also cause undesirable motion blur, but it's usually fine.
3. Record your screen from a bunch of different angles and distances in one clip. 10-20 is more than enough. Hold the camera still in each angle to avoid motion blur and make sure the full chessboard is in view. The following angles are recommended for getting distortion information from the full frame:
   * Chessboard filling whole frame
   * Chessboard seen from distance.
   * Chessboard seen at an angle.
   * Each edge of video frame aligned with edge of chessboard.
   * Corner of chessboard aligned with corner of video.


### Creating camera preset
1. Start the Gyroflow tool, preferably the newest version
2. Open the camera calibrator utility.
3. Open calibration video file using `File > Open file` or `Ctrl + O`.
4. Use the buggy seek bar to find clear frames of the chessboard.
5. Click `Add current frame` for each frame.
6. After adding the first couple frames, it can be useful to click `Process loaded frames` and check `Toggle lens correction` to check the undistorted result.
7. If result is totally wrong or the `RMS error` is very high after adding a frame, click `Remove last frame` or reopen file to reset calibration.
8. After all required frames are added and processed, the straight lines should be straight in the undistorted video. RMS error should be under 5 (pixels).
9. Click `Export preset file` and save the preset as a JSON file.
10. Feel free to send the file to be included as a default preset. Try to name the file something that uniquely identifies the camera + settings, e.g. `GoPro_Hero_8_4K_4by3_wide.json`. At the moment you _shouldn't_ go ahead and make a profile for every single setting, only the one or two you'll be testing out. The information contained in the preset may change, and it would suck to have to redo every single preset.

Example of what calibration result should look like:
![calibrator_screenshot](https://raw.githubusercontent.com/ElvinC/gyroflow/master/media/calibrator_screenshot.png)