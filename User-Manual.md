# Quick Start

Every mark up task starts with loading a video. The video might be a '.mp4' or '.avi' file as well as a dir with video frames saved as images. First of all press 'Load Video' button and choose the video in the dialog window.
Our program is shipped with the test video from MOT dataset set as a bunch of image frames, it can be found in your build directory at 'data/test/MOT16-04/img1/'. You can download additional test video files at the link: ###

![Loading Video](https://github.com/RomanN91/markup_tool_imgs/blob/master/load_video.png?raw=true)

Our program has two 'View Panels' for convenient work with time domain medium such as video. You can choose which viewport shows the needed moment of time with the 'Time Sliders' on the right panel. Then you can scroll through time while keeping time lag between the two panels using 'Simultaneous Navigation' on the left panel.

![Preview and Time navigation](https://github.com/RomanN91/markup_tool_imgs/blob/master/video_preview2.png?raw=true)

To get the automatically marked up tracks press 'Run Object Detection' button. After a while the viewports will display the detected detections and tracks. The same color corresponds to the same ID attached to different detections. A bunch of detections with the same ID forms a track.

![Run Automatic Mark Up](https://github.com/RomanN91/markup_tool_imgs/blob/master/run.png?raw=true)

We've got marked up tracks! Finally save them. You can come back and refine them later.

![Save](https://github.com/RomanN91/markup_tool_imgs/blob/master/save.png?raw=true)

# Manual Refinement of Detections

To help user on refining automatic tracks mark up and speed up the process we came up with the 'Refine Panels' on the right. They contain the most tools you need to refine the tracks in short amount of time.

# Using Load to refine tracks later

After you loaded the video you load precomputed tracks to refine the mark-up.

![Load 1](https://github.com/RomanN91/markup_tool_imgs/blob/master/load_2.png?raw=true)

Finally you got the mark-up that you can refine now.

![Load 2](https://github.com/RomanN91/markup_tool_imgs/blob/master/load_3.png?raw=true)

