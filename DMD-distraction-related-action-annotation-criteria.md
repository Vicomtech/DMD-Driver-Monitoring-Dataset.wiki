The DMD dataset contains events of different nature: distraction, drowsiness and gaze. This page contains the criteria to annotate a set of predefined annotation levels present in the distraction-related recording sessions. 

To annotate the recording sessions we created a mosaic video which synchronously merges the body, face and hands camera streams. This mosaic video should be passed to the [temporal annotation tool (TaTo)](https://github.com/Vicomtech/DMD-Driver-Monitoring-Dataset/tree/master/annotation-tool) to start annotating the sequence or correct a previously annotated session.  

The defined levels describe temporal actions or events which occur when the driver is performing some distraction-related actions. To annotate these temporal actions, we have defined 7 levels of annotation. Basically, there are 7 types of annotations that can be simultaneously present and describe each frame. Each level of annotation has its own set of labels. Within each level, the labels are mutually exclusive, which means for each level a maximum of one label is allowed. 

The distraction-related annotation levels are:

![Distraction Levels](docs/imgs/distraction_levels.png)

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

## Apply automatic interpolation
Some levels can contain labels which share similar characteristics with labels from other levels, although they are not the same from a semantic point of view. For instance, *Drinking* from level **Driver actions** normally require the driver to have the right hand occupied by the bottle, so during this action the **Hands using Wheel** level may be annotated as *Only Left Hand*    To help speed up the annotation process, the annotation tool has interpolation mechanisms which can provide improve the pre-annotation set of labels. 

Applying automatic annotation interpolation is an *optional operation* which could help speed up the annotation process. However, be aware that this option could **overwrite previous manual annotations** so here we explain how to proceed to successfully apply this function

1. Annotate 




On this section, we present the criteria with which the currently available annotations of DMD were annotated. This only includes **Temporal Distraction-related Annotations.** 

To annotate temporal actions, we defined 7 levels of annotations. This means that there are 7 types of annotations that can simultaneously be present and describe one frame. Each level of annotation has its own set of labels which are **mutually exclusive** between them, meaning that, in a single frame, there can only be one label present per level. 

| ID | Level name | # of Labels | Continuos?
| :---         |     :---:      |     :---:      |          ---: |
| 0   | Occlusion in cameras   |    3       | No    |
| 1   | Gaze on Road           |      2     | Yes      |
| 2   | Driver is Talking   |    1       | No    |
| 3   | Hands using Wheel      |      4    | Yes      |
| 4   | Hand on gear   |    1       | No    |
| 5   | Objects in scene   |    3       | No    |
| 6   | Driver Actions      |      14    | Yes      |