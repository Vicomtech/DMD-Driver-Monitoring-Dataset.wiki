Depth information was also captured in the DMD recordings. However, this data is different from the RGB and IR available material. 
In this document, we will explain how we handle and prepare this data, and how you can access it, modify and use it.

### Depth data extraction
The recorded information is inside a rosbag. To extract Depth data (z16 format), we convert the msg to a OpenCV compatible format with 16UC1 encoding.
```python
bridge = CvBridge()
depth_img = bridge.imgmsg_to_cv2(msg, desired_encoding="16UC1")
```
Then, we save it as a .tif image with OpenCV
```python
cv2.imwrite("depth_%06i.tif", depth_img)
```
### Depth images to video
Because the DMD is a video-format dataset, we wanted to provide depth data as a video as well. 
The 16UC1 images are then encoded in a .avi video with FFMPEG, using the FFV1 encoder, which is lossless and compatible with gray16le pixel format.

`ffmpeg -i depth_%06d.tif -c:v ffv1 -crf 0 output.avi`

### Using depth data with DExTool
DEx is our dataset explorer tool, this allows accessing annotations and videos from the DMD and exporting material for training. It has been prepared to handle depth videos so you can **export images** and **sub-videoclips** from this material. 
To export depth with DEx you should follow these steps:
1. Add **"depth"** to the list of **@channels**. You can find the @channels variable at the init() function of file  [accessDMDAnn.py](Vicomtech/DMD-Driver-Monitoring-Dataset/exploreMaterial-tool/accessDMDAnn.py) under “-- CONTROL VARIABLES --“ comment. You can specify whether you want to get images or videos with the @material variable.
1. Run DExTool.py and select the "export material for training:[0]" option.
1. Enter the destination path.
1. Choose the option of how you want to export material: from an entire group, just from one session, or material of one specific VCD.
1. Paste the corresponding path of the material you chose above (group's material path, session path or VCD path).
1. Go to your destination path and the data should be inside "dmd-depth" folder following the same DMD structure.
