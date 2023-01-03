The DMD dataset contains events of different nature: distraction, drowsiness, hands and gaze. On this section, we present the criteria with which the currently available annotations of DMD were annotated. This only includes **Temporal Drowsiness-related Annotations.** 


## DMD video streams
The DMD dataset is composed of synchronized video streams from 3 different cameras. Each camera was placed to capture the activity of certain regions of the vehicle's cabin. In particular, they focus on parts of the driver. Namely, there is a stream which captures the body activity, one for the face and head and other to capture the hand's activity. Therefore we name these streams as body, face and hands camera, respectively. 

To annotate the recording sessions we created a mosaic video which synchronously merges the body, face and hands camera streams. This mosaic video should be passed to the [temporal annotation tool (TaTo)](https://github.com/Vicomtech/DMD-Driver-Monitoring-Dataset/tree/master/annotation-tool) to start annotating the sequence or correct a previously annotated session.  

## Annotation Levels
The defined levels describe temporal actions or events which occur when the driver is performing some distraction-related actions. To annotate temporal actions, we defined 4 levels of annotations. Basically, there are 4 types of annotations that can simultaneously be present and describe one frame. Each level of annotation has its own set of labels. Within each level, the labels are **mutually exclusive**, meaning that, for each level a maximum of one label is allowed. 

The drowsiness-related annotation levels are:

<p align="center">
    <img src="docs/imgs/drowsiness_levels.png" alt="drowsiness-levels">
</p>

Depending on the annotation level, some require to have a label for each frame in the video, this is represented with a full cell in the above table (Level 1), while the annotations that can have intervals with the absence of labels are represented with a shorter filled cell (Level 0, 1  and 2).

## Annotation instructions
The following sections describe the criteria to be taken when annotating drowsiness-related actions in the DMD dataset. 

---

### Level 0: Occlusion in cameras
An occlusion is an event that happens when above **50%-60%** of the **camera view is covered** by the driver's own body or any other object and **the scene is not recognizable**. Since the dataset contains streams from 3 different cameras and each camera focus on specific parts of the driver (i.e. face, body and hands), special attention should be given to the relevant (objective) part of the driver. This means, for instance, if in the *hands video* the hands and wheel can not be recognized, then there is an occlusion.

#### Streams used for annotation
To annotate this level, all three streams (**face camera, body camera and hands camera**) should be considered equally to assign the corresponding labels. 

#### Labels
If there is a frame where there is an occlusion in one of the cameras, you should label the frame with one of the following labels:

<table>
    <thead>
        <tr>
            <th>Key</th>
            <th><span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>Label<span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>
            </th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><kbd>0</kbd></td>
            <td align="center">Face occlusion</td>
            <td>Stream from face camera is occluded and cannot recognize the action the driver is performing</td>
        </tr>
        <tr>
            <td><kbd>1</kbd></td>
            <td align="center">Body occlusion</td>
            <td>Stream from body camera is occluded and cannot recognize the action the driver is performing</td>
        </tr>
        <tr>
            <td><kbd>2</kbd></td>
            <td align="center">Hands occlusion</td>
            <td>Stream from hands camera is occluded and cannot recognize the action the driver is performing</td>
        </tr>
        <tr>
            <td align="center" colspan=3>
            <b>Examples</b>
            </td>
        </tr>
        <tr>
            <td colspan=3>
                <table border="0">
                    <tr>
                        <td><p align="center"><b>Occlusion</b></p><img src="docs/distraction-samples/occlusion.gif" alt="occlusion" width="450px"></td>
                        <td><p align="center"><b>No Occlusion</b></p><img src="docs/distraction-samples/noocc.gif" alt="no-occlusion" width="450px"></td>
                    </tr>
                </table>
            </td>
        </tr>
    </tbody>
</table>

#### Special remarks
:heavy_check_mark: It is possible there is some ambiguity when defining if there is an occlusion. Especially in the hands camera, since some actions such as talking to the phone, hair and makeup could occlude part of the scene. However, **if is it is possible to certainly recognize the driver actions then it should not be considered as an occlusion**.

:heavy_check_mark: In this level, only one camera can be annotated as occluded. We have seen there is not any case in which there is a simultaneous occlusion in two or three video streams. 

:warning: **If the current frame has no occlusion in any of the cameras then leave it without label**. To clear a label press <kbd>.</kbd>

---

### Level 1: Eyes state
In this level, it is required to identify in which of the following states the eyes of the driver are.

#### Streams used for annotation
To annotate this level, the **face camera** is primarily used.

#### Labels

<table>
    <thead>
        <tr>
            <th>Key</th>
            <th><span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>Label<span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span></th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><kbd>0</kbd></td>
            <td align="center">Opened</td>
            <td>The eyes are not in a transitory state (closing or opening). It is opened without movement.<span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span></td>
        </tr>
        <tr>
            <td align="center" colspan=3>
            <b>Examples</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3><img src="docs/drowsiness-samples/1open.png" alt="opened" width="450px"></td>
        </tr>
        <tr>
            <td><kbd>1</kbd></td>
            <td align="center">Closed</td>
            <td>The eyes are not in a transitory state (closing or opening). It is closed, without movement.</td>
        </tr>
        <tr>
            <td align="center" colspan=3>
            <b>Examples</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3><img src="docs/drowsiness-samples/2closed.png" alt="closed" width="450px"></td>
        </tr>
        <tr>
            <td><kbd>2</kbd></td>
            <td align="center">Opening</td>
            <td>This movement starts in the frame where the eyelid starts going up and finishes when the eyelid starts to go down (eye closing)  or stays up ending in an opened eye state. </td>
        </tr>
        <tr>
            <td align="center" colspan=3>
            <b>Examples</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3><img src="docs/drowsiness-samples/3opening.gif" alt="opening" width="450px"></td>
        </tr>
        <tr>
            <td><kbd>3</kbd></td>
            <td align="center">Closing</td>
            <td>This movement starts in the frame where the eyelid starts going down and finishes when the eyelid starts to go up (eye-opening) or stays down ending in a closed eye state. </td>
        </tr>
        <tr>
            <td align="center" colspan=3>
            <b>Examples</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3><img src="docs/drowsiness-samples/4closing.gif" alt="closing" width="450px"></td>
        </tr>
        <tr>
            <td><kbd>4</kbd></td>
            <td align="center">Undefined</td>
            <td>This label is proposed to annotate the situations that don't fit in any of the above descriptions or can’t be identified because of occlusions. </td>
        </tr>
    </tbody>
</table>

#### Special remarks

:warning: **There must be a label of this level in all frames**

---

### Level 2: Blinks
This annotation should be present during a blinking. The blinks usually occur when the driver changes the gazing zone. 

#### Streams used for annotation
To annotate this level, the **face camera** is primarily used. 

#### Labels

<table>
    <thead>
        <tr>
            <th>Key</th>
            <th><span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>Label<span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span></th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><kbd>0</kbd></td>
            <td align="center">Blinking</td>
            <td>The annotation should go from when the driver starts closing the eyes until they are completely open again. Take into account that some people don't fully close their eyes when blinking; they close half their eyes. <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span></td>
        </tr>
    </tbody>
</table>

#### Special remarks

:warning: **If in the current frame the driver is not blinking then leave it without label**. To clear a label press <kbd>.</kbd>

---

### Level 3: Yawning
In this level, it is required to know whether the driver is yawning, discriminating if she/he is doing it while covering the mouth with one hand or not.

#### Streams used for annotation
To annotate this level, the **hands camera** is primarily used, although the **body camera** can be useful to validate the annotation 

#### Labels
<table>
    <thead>
        <tr>
            <th>Key</th>
            <th><span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>Label<span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span></th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><kbd>0</kbd></td>
            <td align="center">Yawning with hand</td>
            <td>It starts from the frame where the hand is visible in the camera and **it is moving** towards the driver's mouth. It finishes when the hand is moving away from the face and starts to go out of the scene or stops moving ( in case the hand is visible in the steering wheel). <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span> <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span> <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span> <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span> <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span> <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span></td>
        </tr>
        <tr>
            <td align="center" colspan=3>
            <b>Examples</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3><img src="docs/drowsiness-samples/yawith.gif" alt="Yawning-with-hand" width="450px"></td>
        </tr>
        <tr>
            <td><kbd>1</kbd></td>
            <td align="center">Yawning without hand</td>
            <td>It starts from the frame where the driver starts opening his mouth to yawn. It finishes when the mouth closes. If the driver starts with a “yawning with hand” movement, but he/she takes out the hand from the action, it should be annotated as “yawning without hand”, only the interval that doesn't include the hand in the action.</td>
        </tr>
        <tr>
            <td align="center" colspan=3>
            <b>Examples</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3><img src="docs/drowsiness-samples/yawithou.gif" alt="Yawning-without-hand" width="450px"></td>
        </tr>
    </tbody>
</table>

#### Special remarks

:warning: **If in the current frame the driver is not yawning then leave it without label**. To clear a label press <kbd>.</kbd>

