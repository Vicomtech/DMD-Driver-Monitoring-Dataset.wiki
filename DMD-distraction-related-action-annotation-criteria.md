The DMD dataset contains events of different nature: distraction, drowsiness and gaze. On this section, we present the criteria with which the currently available annotations of DMD were annotated. This only includes **Temporal Distraction-related Annotations.** 


## DMD video streams
The DMD dataset is composed of synchronized video streams from 3 different cameras. Each camera was placed to capture the activity of certain regions of the vehicle's cabin. In particular, they focus on parts of the driver. Namely, there is a stream which capture the body activity, one for the face and head and other to capture the hands activity. Therefore we name these streas as body, face and hands camera, respectively. 

To annotate the recording sessions we created a mosaic video which synchronously merges the body, face and hands camera streams. This mosaic video should be passed to the [temporal annotation tool (TaTo)](https://github.com/Vicomtech/DMD-Driver-Monitoring-Dataset/tree/master/annotation-tool) to start annotating the sequence or correct a previously annotated session.  

## Annotation Levels
The defined levels describe temporal actions or events which occur when the driver is performing some distraction-related actions. To annotate these temporal actions, we have defined 7 levels of annotation. This means, there are 7 types of annotations that can be simultaneously present and describe each frame. Each level of annotation has its own set of labels. Within each level, the labels are **mutually exclusive**, meaning that, for each level a maximum of one label is allowed. 

The distraction-related annotation levels are:

![Distraction Levels](docs/imgs/distraction_levels.png)

| ID | Level name | # of Labels | Continuos?
| :---         |     :---:      |     :---:      |          ---: |
| 0   | Occlusion in cameras   |    3       | No    |
| 1   | Gaze on Road           |      2     | Yes      |
| 2   | Driver is Talking   |    1       | No    |
| 3   | Hands using Wheel      |      4    | Yes      |
| 4   | Hand on gear   |    1       | No    |
| 5   | Objects in scene   |    3       | No    |
| 6   | Driver Actions      |      14    | Yes      |

Depending on the annotation level, some require to have a label for each frame in the video (this is represented with a full cell in the previous table) while the annotation of other levels can have intervals with absence of labels (this is represented with a shorter filled cell in the previous table).

The Annotation Levels that **DON’T need annotations for all frames** are:
- 0: Occlusion in cameras
- 2: Driver is Talking
- 4: Hand on Gear
- 5: Objects in the scene

The Annotation Levels that **MUST have annotations for all frames** are:
- 1: Gaze on Road
- 3: Hands using Wheel
- 6: Driver actions

## Apply automatic annotation interpolation :warning:
Some levels can contain labels which share similar characteristics with labels from other levels, although they are not the same from a semantic point of view. For instance, *Drinking* from level **Driver actions** normally require the driver to have the right hand occupied by the bottle, so during this action the **Hands using Wheel** level may be annotated as *Only Left Hand*. The TaTo tool was developed to include these rules when annotating **distraction-related actions** . Therefore, speeding up the whole annotation process.

This interpolation is domain specific and depends on the semantic characteristics of the labels. For the distraction-related levels defined in the DMD dataset, annotating the level **Driver actions** is the starting point since then the implemented rules are applied to the rest of level. 

Applying automatic annotation interpolation is an *optional operation* which could help speed up the annotation process. However, be aware that this option could **overwrite previous manual annotations** so here we explain how to proceed to successfully apply this function.

1. Manually annotate level **Driver actions**. 
2. When finished step 1, press <kbd>X</kbd> to apply rules and generate pre-annotations in other levels. 
3. Continue annotating any of the other levels

## Annotation instructions
The following sections describe the criteria to be taken when annotating distraction-related actions in the DMD dataset. 

---

### Level 0: Occlusion in cameras
An occlusion is an event that happens when above **50%-60%** of the **camera view is covered** by the driver's own body or any other object and **the scene is not recognizable**. Since the dataset contains streams from 3 different cameras and each camera focus on specific parts of the driver (i.e. face, body and hands), special attention should be given to the relevant (objective) part of the driver. This means, for instance, if in the *hands video* the hands and wheel can not be recognized, then there is an occlusion.

#### Streams used for annotation
To annotate this level, all three streams (**face camera, body camera and hands camera**) should be considered equally to assign the corresponding labels. 

#### Labels
If there is a frame where there is an occlusion in one of the cameras, you should label the frame with one of the following labels:

<table class="center">
    <thead>
        <tr>
            <th>Key</th>
            <th>Label</th>
            <th>Description</th>
            <th>Examples</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><kbd>0</kbd></td>
            <td>Face occlusion</td>
            <td>Stream from face camera is occluded and cannot recognize the action the driver is performing</td>
            <td rowspan=3><img src="docs/distraction-samples/occlusion.gif" alt="Occlusion" width="690"></td>
        </tr>
        <tr>
            <td><kbd>1</kbd></td>
            <td>Body occlusion</td>
            <td>Stream from body camera is occluded and cannot recognize the action the driver is performing</td>
        </tr>
        <tr>
            <td><kbd>2</kbd></td>
            <td>Hands occlusion</td>
            <td>Stream from hands camera is occluded and cannot recognize the action the driver is performing</td>
        </tr>
    </tbody>
</table>

#### Special remarks
:heavy_check_mark: It is possible there is some ambiguity when defining if there is an occlusion. Specially in the hands camera, since some actions such as talking to the phone, hair and makeup could occlude part of the scene. However, **if is it is possible to certainly recognize the driver actions then it should not be considered as an occlusion**.

:heavy_check_mark: In this level only one camera can be annotated as occluded. We have seen there is not any case in which there is simultaneous occlusion in two or three video streams. 

:warning: **If the current frame has no occlusion in any of the cameras then leave it without label**. To clear a label press <kbd>.</kbd>

---

### Level 1: Gaze on road
In this level, it is necessary to know whether the driver is putting all his/her visual attention on driving. This can be acquired by identifying if the driver is **looking at the road or related driver zones** (rear mirrors, left/right windows to check for other cars) or not (mobile phone, radio, lap, wheel, behind)

#### Streams used for annotation
To annotate this level, the **face camera** is primarily used, although the **body camera** can be useful to decide doubtful cases. 

#### Labels

<table>
    <thead>
        <tr>
            <th>Key</th>
            <th>Label</th>
            <th>Description</th>
            <th>Examples</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><kbd>0</kbd></td>
            <td>Looking at the road</td>
            <td>When the driver is looking at the  the front road, rear mirrors, left/right windows</td>
            <td> </td>
        </tr>
        <tr>
            <td><kbd>1</kbd></td>
            <td>Not Looking at the road</td>
            <td>The driver is not looking at the road elements</td>
            <td> </td>
        </tr>
    </tbody>
</table>

#### Special remarks
:heavy_check_mark: If the driver is continuously looking at the road and small closed eyes events occur (i.e. fast blinks), this small events should be considered as ***looking at the road***

:warning: **There must be a label of this level in all frames**

---

### Level 2: Driver is talking
In this level, it is necessary to know whether the driver talking. 

#### Streams used for annotation
To annotate this level, the **face camera** is primarily used, although the **body camera** can be useful to decide doubtful cases. 

#### Labels
<table>
    <thead>
        <tr>
            <th>Key</th>
            <th>Label</th>
            <th>Description</th>
            <th>Examples</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><kbd>0</kbd></td>
            <td>Talking</td>
            <td>The driver is moving his/her lips in an action that clearly corresponds to talking</td>
            <td><img src="docs/distraction-samples/talking.gif" alt="Talking" width="690"/></td>
        </tr>
    </tbody>
</table>

#### Special remarks
:heavy_check_mark: Put a label only when the driver is talking. 

:warning: **If in the current frame the driver is not talking then leave it without label**. To clear a label press <kbd>.</kbd>

---

### Level 3: Hands using wheel
In this level, it is necessary to annotate the driver's involvement of his/her hands in the driving task. This can be confusing, but thinking about the proportion of the interaction of each hand with the steering wheel can be useful.  

#### Streams used for annotation
To annotate this level, the **hands camera** is primarily used, although the **body camera** can be useful to validate the annotation 

#### Labels
<table>
    <thead>
        <tr>
            <th>Key</th>
            <th>Label</th>
            <th>Description</th>
            <th>Examples</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><kbd>0</kbd></td>
            <td>Both</td>
            <td>Both hands participate in the driving task</td>
            <td><img src="docs/distraction-samples/bothHands.gif" alt="Talking" width="690"/></td>
        </tr>
        <tr>
            <td><kbd>1</kbd></td>
            <td>Only Right</td>
            <td>Only right hand participates in the driving task</td>
            <td><img src="docs/distraction-samples/onlyRight.gif" alt="Talking" width="690"/></td>
        </tr>
        <tr>
            <td><kbd>2</kbd></td>
            <td>Only Left</td>
            <td>Only left hand participates in the driving task</td>
            <td><img src="docs/distraction-samples/onlyLeft.gif" alt="Talking" width="690"/></td>
        </tr>
        <tr>
            <td><kbd>3</kbd></td>
            <td>None</td>
            <td>No hand participates in the driving task</td>
            <td><img src="docs/distraction-samples/noneHands.gif" alt="Talking" width="690"/></td>
        </tr>
    </tbody>
</table>

#### Special remarks
:heavy_check_mark: If the driver **releases the steering wheel** with one or both hands momentarily but their hands are positioned to perform the driving task, then it should be considered that his/her hand or hands are using the wheel.  

:warning: **There must be a label of this level in all frames**


