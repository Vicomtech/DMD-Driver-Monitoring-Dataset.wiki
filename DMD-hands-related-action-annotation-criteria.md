The DMD dataset contains events of different nature: distraction, drowsiness, hands and gaze. On this section, we present the criteria with which the currently available annotations of DMD were annotated. This only includes **Temporal Drowsiness-related Annotations.** 


## DMD video streams
The DMD dataset is composed of synchronized video streams from 3 different cameras. Each camera was placed to capture the activity of certain regions of the vehicle's cabin. In particular, they focus on parts of the driver. Namely, there is a stream which captures the body activity, one for the face and head and other to capture the hand's activity. Therefore we name these streams as body, face and hands camera, respectively. 

To annotate the recording sessions we created a mosaic video which synchronously merges the body, face and hands camera streams. This mosaic video should be passed to the [temporal annotation tool (TaTo)](https://github.com/Vicomtech/DMD-Driver-Monitoring-Dataset/tree/master/annotation-tool) to start annotating the sequence or correct a previously annotated session.  

## Annotation Levels
The defined levels describe temporal actions or events which occur when the driver is performing some hands-related actions. To annotate temporal actions, we defined 4 levels of annotations. Basically, there are 4 types of annotations that can simultaneously be present and describe one frame. Each level of annotation has its own set of labels. Within each level, the labels are **mutually exclusive**, meaning that, for each level a maximum of one label is allowed. 

The hands-related annotation levels are:

<p align="center">
    <img src="docs/imgs/hands_levels.png" alt="hands-levels">
</p>

Depending on the annotation level, some require to have a label for each frame in the video, this is represented with a full cell in the above table (Level 1 and 3), while the annotations that can have intervals with the absence of labels are represented with a shorter filled cell (Level 0 and 2).

## Annotation instructions
The following sections describe the criteria to be taken when annotating hands-related actions in the DMD dataset. 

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

### Level 1: Hands on Wheel
In this level, we want to annotate the driver’s hands position task. You must annotate the corresponding label of how the driver has his/her hands on the steering wheel. If both hands are touching the wheel, then it should be annotated as Both, etc. 


#### Streams used for annotation
To annotate this level, the **hands camera** is primarily used.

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
            <td align="center">Both</td>
            <td>None of the hands are on the wheel. They are both not touching the wheel. <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span></td>
        </tr>
        <tr>
            <td><kbd>1</kbd></td>
            <td align="center">Only Right"</td>
            <td>The driver has his/her left off the wheel and it is not being used to drive (nor involved in the driving task), only the right hand is touching the wheel. </td>
        </tr>
        <tr>
            <td><kbd>2</kbd></td>
            <td align="center">Only Left</td>
            <td>The driver has his/her right off the wheel and it is not being used to drive (nor involved in the driving task), only the left hand is touching the wheel.</td>
        </tr>
        <tr>
            <td><kbd>3</kbd></td>
            <td align="center">None</td>
            <td>The driver does not have any hand on the wheel.</td>
        </tr>
    </tbody>
</table>

#### Special remarks

:warning: **There must be a label of this level in all frames**

---

### Level 2: Transition
A transition is when the driver takes the control of the driving task (get both or one hand on the wheel) or when gives away the control to the car (let go of the steering wheel and there are no hands on). 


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
            <td align="center">Taking</td>
            <td>The driver regains control of the driving and takes the steering wheel. <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span></td>
        </tr>
        <tr>
            <td><kbd>1</kbd></td>
            <td align="center">Giving</td>
            <td>The driver gives control to the autonomous car and lets go of the wheel.  <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span></td>
        </tr>
    </tbody>
</table>

#### Special remarks

:warning: **If in the current frame has no transition, then leave it without label**. To clear a label press <kbd>.</kbd>

---

### Level 3: Moving hands
In this level is important to describe if the person is moving their hands to drive or not. 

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
            <td align="center">Moving</td>
            <td>The driver is moving their hands while driving.<span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span></td>
        </tr>
        <tr>
            <td><kbd>1</kbd></td>
            <td align="center">Not Moving</td>
            <td>The driver is not moving their hands while driving.</td>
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

:warning: **There must be a label of this level in all frames**

