The DMD dataset contains events of different nature: distraction, drowsiness, hands and gaze. On this section, we present the criteria with which the currently available annotations of DMD were annotated. This only includes **Temporal Distraction-related Annotations.** 


## DMD video streams
The DMD dataset is composed of synchronized video streams from 3 different cameras. Each camera was placed to capture the activity of certain regions of the vehicle's cabin. In particular, they focus on parts of the driver. Namely, there is a stream which captures the body activity, one for the face and head and other to capture the hand's activity. Therefore we name these streams as body, face and hands camera, respectively. 

To annotate the recording sessions we created a mosaic video which synchronously merges the body, face and hands camera streams. This mosaic video should be passed to the [temporal annotation tool (TaTo)](https://github.com/Vicomtech/DMD-Driver-Monitoring-Dataset/tree/master/annotation-tool) to start annotating the sequence or correct a previously annotated session.  

## Annotation Levels
The defined levels describe temporal actions or events which occur when the driver is performing some distraction-related actions. To annotate these temporal actions, we have defined 7 levels of annotation. This means, there are 7 types of annotations that can be simultaneously present and describe each frame. Each level of annotation has its own set of labels. Within each level, the labels are **mutually exclusive**, meaning that, for each level a maximum of one label is allowed. 

The distraction-related annotation levels are:

<p align="center">
    <img src="docs/imgs/distraction_levels.png" alt="distraction-levels">
</p>

Depending on the annotation level, some require to have a label for each frame in the video (this is represented with a full cell in the previous table) while the annotation of other levels can have intervals with an absence of labels (this is represented with a shorter filled cell in the previous table).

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

This interpolation is domain-specific and depends on the semantic characteristics of the labels. For the distraction-related levels defined in the DMD dataset, annotating the level **Driver actions** is the starting point since then the implemented rules are applied to the rest of the level. 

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

### Level 1: Gaze on road
In this level, it is necessary to know whether the driver is putting all his/her visual attention on driving. This can be acquired by identifying if the driver is **looking at the road or related driver zones** (rear mirrors, left/right windows to check for other cars) or not (mobile phone, radio, lap, wheel, behind)

#### Streams used for annotation
To annotate this level, the **face camera** is primarily used, although the **body camera** can be useful to decide doubtful cases. 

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
            <td align="center">Looking at the road</td>
            <td>When the driver is looking at the  the front road, rear mirrors, left/right windows.<span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span></td>
        </tr>
        <tr>
            <td align="center" colspan=3>
            <b>Examples</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3><img src="docs/distraction-samples/gazeOn.gif" alt="looking-road" width="450px"></td>
        </tr>
        <tr>
            <td><kbd>1</kbd></td>
            <td align="center">Not Looking at the road</td>
            <td>The driver is not looking at the road elements.</td>
        </tr>
        <tr>
            <td align="center" colspan=3>
            <b>Examples</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3><img src="docs/distraction-samples/gazeOff.gif" alt="not-looking-road" width="450px"></td>
        </tr>
    </tbody>
</table>

#### Special remarks
:heavy_check_mark: If the driver is continuously looking at the road and small closed eyes events occur (i.e. fast blinks), these small events should be considered as ***looking at the road***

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
            <th><span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>Label<span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span></th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><kbd>0</kbd></td>
            <td align="center">Talking</td>
            <td>The driver is moving his/her lips in an action that clearly corresponds to talking. <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span></td>
        </tr>
        <tr>
            <td align="center" colspan=3>
            <b>Examples</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3><img src="docs/distraction-samples/talking.gif" alt="Talking" width="450px"></td>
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
            <th><span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span>Label<span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span></th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><kbd>0</kbd></td>
            <td align="center">Both</td>
            <td>Both hands participate in the driving task. <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span> <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span> <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span> <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span> <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span> <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span></td>
        </tr>
        <tr>
            <td align="center" colspan=3>
            <b>Examples</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3><img src="docs/distraction-samples/bothHands.gif" alt="both-hands" width="450px"></td>
        </tr>
        <tr>
            <td><kbd>1</kbd></td>
            <td align="center">Only Right</td>
            <td>Only right hand participates in the driving task.</td>
        </tr>
        <tr>
            <td align="center" colspan=3>
            <b>Examples</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3><img src="docs/distraction-samples/onlyRight.gif" alt="only-right" width="450px"></td>
        </tr>
        <tr>
            <td><kbd>2</kbd></td>
            <td align="center">Only Left</td>
            <td>Only left hand participates in the driving task.</td>
        </tr>
        <tr>
            <td align="center" colspan=3>
            <b>Examples</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3><img src="docs/distraction-samples/onlyLeft.gif" alt="only-left" width="450px"></td>
        </tr>
        <tr>
            <td><kbd>3</kbd></td>
            <td align="center">None</td>
            <td>No hand participates in the driving task.</td>
        </tr>
        <tr>
            <td align="center" colspan=3>
            <b>Examples</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3><img src="docs/distraction-samples/noneHands.gif" alt="none-hands" width="450px"></td>
        </tr>
    </tbody>
</table>

#### Special remarks
:heavy_check_mark: If the driver **releases the steering wheel** with one or both hands momentarily but their hands are positioned to perform the driving task, then it should be considered that his/her hand or hands are using the wheel.  

:warning: **There must be a label of this level in all frames**

---

### Level 4: Hand on Gear
In this level, it is necessary to know whether the driver has his/her hand on the gear.  

#### Streams used for annotation
To annotate this level, both **hands camera** and **body camera** can be useful. 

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
            <td align="center">Hand on gear</td>
            <td>The driver has his/her hand on the gear lever. <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span> <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span> <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span> <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span> <span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span></td>
        </tr>
        <tr>
            <td align="center" colspan=3>
            <b>Examples</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3><img src="docs/distraction-samples/handOnGear.gif" alt="hand-on-gear" width="450px"></td>
        </tr>
    </tbody>
</table>

#### Special remarks
:heavy_check_mark: Put the label when the driver is either holding the gear lever or is changing the gear. 

:warning: **If the driver is not doing any of these actions then leave the frame without annotation**. To clear a label press <kbd>.</kbd>

---

### Level 5: Objects in the scene
In this level, we want to know if there is an object visible in the scene (captured from any to the cameras). 

#### Streams used for annotation
To annotate this level, all the **three cameras** should be observed carefully to check the presence of the target objects. 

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
            <td align="center">Cellphone</td>
            <td>A cellphone appears in the scene</td>
        </tr>
        <tr>
            <td align="center" colspan=3>
            <b>Examples</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3><img src="docs/distraction-samples/cellphone-face.gif" alt="cellphone-face" width="280px"> <img src="docs/distraction-samples/cellphone-body.gif" alt="cellphone-body" width="280px"> <img src="docs/distraction-samples/cellphone-hands.gif" alt="cellphone-hands" width="280px"></td>
        </tr>
        <tr>
            <td><kbd>1</kbd></td>
            <td align="center">Hair Comb</td>
            <td>A hair comb appears in the scene</td>
        </tr>
        <tr>
            <td align="center" colspan=3>
            <b>Examples</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3><img src="docs/distraction-samples/comb-face.gif" alt="hair-comb-face" width="280px"> <img src="docs/distraction-samples/comb-body.gif" alt="hair-comb-body" width="280px"> <img src="docs/distraction-samples/comb-hands.gif" alt="hair-comb-hands" width="280px"></td>
        </tr>
        <tr>
            <td><kbd>2</kbd></td>
            <td align="center">Bottle</td>
            <td>A bottle appears in the scene</td>
        </tr>
        <tr>
            <td align="center" colspan=3>
            <b>Examples</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3><img src="docs/distraction-samples/bottle-face.gif" alt="bottle-face" width="280px"> <img src="docs/distraction-samples/bottle-body.gif" alt="bottle-body" width="280px"> <img src="docs/distraction-samples/bottle-hands.gif" alt="bottle-hands" width="280px"></td>
        </tr>
    </tbody>
</table>

#### Special remarks
:heavy_check_mark: Put any of these labels only when the object is fully or partially visible in any of the three video streams. 

:warning: **In in the current frame there is not any visible object from the list, then leave the frame without label**. To clear a label press <kbd>.</kbd>

---

### Level 6: Driver Actions
In this level, we want to know which of the listed activities the driver is doing. There are 13 defined activities with instructed characteristics. An additional label *"unclassified"* is also available to annotate any other activity the driver might be doing but doesn't correspond to the previously defined actions. 
To annotate this level you may start from previously annotated data. Therefore the goal is to correct any mistakes in previous annotations.  

#### Streams used for annotation
To annotate this level, the **body camera** is the most useful stream to identify actions. However, the **face cameras** and **hands camera** can support the annotation process.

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
            <td align="center">Safe Driving</td>
            <td>When driving without doing any other activities</td>
        </tr>
        <tr>
            <td align="center" colspan=3>
            <b>Examples</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3><img src="docs/distraction-samples/save.gif" alt="save-driving" width="450px"></td>
        </tr>
        <tr>
            <td><kbd>1</kbd></td>
            <td align="center">Texting (Right)</td>
            <td>Starts when the driver just grabbed the phone and holds it at the wheel level. Finishes, when the person pretends to leave the phone aside (start the <em>"reach side"</em> action) and his/her hand is halfway between the wheel and the side space.</td>
        </tr>
        <tr>
            <td align="center" colspan=3>
            <b>Examples</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3><img src="docs/distraction-samples/textRight.gif" alt="text-right" width="450px"></td>
        </tr>
        <tr>
            <td><kbd>2</kbd></td>
            <td align="center">Phone call (Right)</td>
            <td>Starts when the driver has just grabbed the phone and starts to raise it from the wheel level to his/her head. Finishes, when the person puts down the phone and pretends to start the <em>“reach side”</em> action and his/her hand is halfway between the wheel and the side space. <br><b>If the driver holds the phone at the wheel level for more than 15 frames, then it should be labeled as Texting (Left or Right depending hand the driver is holding the cell phone with).</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3>
            <b>Examples</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3><img src="docs/distraction-samples/callRight.gif" alt="phone-call-right" width="450px"></td>
        </tr>
        <tr>
            <td><kbd>3</kbd></td>
            <td align="center">Texting (Left)</td>
            <td>Starts when the driver just grabbed the phone and holds it at the wheel level. Finishes, when the person pretends to leave the phone aside (start the <em>"reach side"</em> action) and his/her hand is halfway between the wheel and the side space.</td>
        </tr>
        <tr>
            <td align="center" colspan=3>
            <b>Examples</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3><img src="docs/distraction-samples/textLeft.gif" alt="text-left" width="450px"></td>
        </tr>
        <tr>
            <td><kbd>4</kbd></td>
            <td align="center">Phone call (Left)</td>
            <td>Starts when the driver has just grabbed the phone and starts to raise it from the wheel level to his/her head. Finishes, when the person puts down the phone and pretends to start the <em>“reach side”</em> action and his/her hand is halfway between the wheel and the side space.
            <br><b>If the driver holds the phone at the wheel level for more than 15 frames, then it should be labeled as Texting (Left or Right depending the hand the driver is holding the cell phone with).</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3>
            <b>Examples</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3><img src="docs/distraction-samples/callLeft.gif" alt="phone-call-left" width="450px"></td>
        </tr>
        <tr>
            <td><kbd>5</kbd></td>
            <td align="center">Radio</td>
            <td>Starts when the driver’s hand is halfway between the wheel and the radio. Finishes when the driver’s hand is halfway the radio and the wheel.
            <br><b>During the whole action the driver should be interacting with the infotainment system.</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3>
            <b>Examples</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3><img src="docs/distraction-samples/radio.gif" alt="radio" width="450px"></td>
        </tr>
        <tr>
            <td><kbd>6</kbd></td>
            <td align="center">Drinking</td>
            <td>Starts when the driver has just grabbed the bottle and starts to raise it to his/her head. Finishes, when the driver puts down the bottle and pretends to start the <em>“reach side”</em> action and his/her hand is halfway between the wheel and the side space.
            <br><b>If the driver holds the bottle at the wheel level (in the lap) for more than 15 frames, then it should be labeled as unclassified.</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3>
            <b>Examples</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3><img src="docs/distraction-samples/drink.gif" alt="drinking" width="450px"></td>
        </tr>
        <tr>
            <td><kbd>7</kbd></td>
            <td align="center">Reach Side</td>
            <td>Starts when the driver has the intention to turn right and grab/leave something from/to the side (cellphone, bottle or hair comb), and his/her hand is halfway between the wheel and the side space.  Finishes, when the driver turns back on his/her position.
            <br><b>This action should be before and after the actions that involve interactions with objects.</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3>
            <b>Examples</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3><img src="docs/distraction-samples/reachSi.gif" alt="reach-side" width="450px"></td>
        </tr>
        <tr>
            <td><kbd>8</kbd></td>
            <td align="center">Hair and Makeup</td>
            <td>Starts when the driver has just grabbed the hair comb and starts moving the hand towards his/her head. Finishes, when the driver has put down the hair comb and pretends to start the <em>“reach side”</em> action to leave the hair comb aside and his/her hand is halfway the wheel and the side space.
            <br><b>If the driver holds the hair comb at the wheel level for more than 15 frames, then it should be labeled as unclassified.</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3>
            <b>Examples</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3><img src="docs/distraction-samples/hair.gif" alt="hair" width="450px"></td>
        </tr>
        <tr>
            <td><kbd>9</kbd></td>
            <td align="center">Talking to passenger</td>
            <td>Starts when the driver starts turning his/her head to <b>look and talk</b> to the right passenger. Finishes when the driver turns his/her head to look at the road (if the person keeps talking while looking at the road, it should be considered as <em>“Safe Driving”</em>).
            <br>While driving, the driver may move his head and talk to the passenger several times. <b>Each time should be considered a separate action.</b>
            <br>If the driver turns his head, he/she is not talking and the movement lasts less than 15 frames, it should be considered as <em>“Safe Driving”</em>)
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3>
            <b>Examples</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3><img src="docs/distraction-samples/talkPass.gif" alt="talking-passenger" width="450px"></td>
        </tr>
        <tr>
            <td><kbd>/</kbd></td>
            <td align="center">Reach Backseat</td>
            <td>Starts when the driver starts turning his/her body to reach the backseat. Finishes when the driver turns back on his/her normal position.
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3>
            <b>Examples</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3><img src="docs/distraction-samples/reachBeh.gif" alt="reach-backseat" width="450px"></td>
        </tr>
        <tr>
            <td><kbd>*</kbd></td>
            <td align="center">Change Gear</td>
            <td>Starts when the driver has the intention to change gear and his/her hand is halfway between the wheel and the gear.  Finishes when the driver turns back on his/her position and his/her hand is halfway between the gear and the wheel. In case the driver leaves his/her hand on the gear, the action finishes when the arm movement has stopped. 
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3>
            <b>Examples</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3><img src="docs/distraction-samples/changeGear.gif" alt="change-gear" width="450px"></td>
        </tr>
        <tr>
            <td><kbd>-</kbd></td>
            <td align="center">Stand Still-Waiting</td>
            <td>Starts when the driver performs none of the above activities, has none hands on the wheel and is quiet or calm. Finishes when the driver starts performing any activity.
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3>
            <b>Examples</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3><img src="docs/distraction-samples/still.gif" alt="still" width="450px"></td>
        </tr>
        <tr>
            <td><kbd>+</kbd></td>
            <td align="center">Unclassified</td>
            <td>When the driver is performing any other activity that doesn’t correspond to the defined above. (ex. clapping at the beginning, holding an object).
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3>
            <b>Examples</b>
            </td>
        </tr>
        <tr>
            <td align="center" colspan=3><img src="docs/distraction-samples/undefined.gif" alt="unclassified" width="450px"></td>
        </tr>
    </tbody>
</table>

#### Special remarks
:heavy_check_mark: There are pre-annotations for this level, you can overwrite the frame’s label if it is wrong.

:warning: **There must be a label from this level in all frames**.