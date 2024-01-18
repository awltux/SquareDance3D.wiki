**IMPLEMENTATION SPECIFIC**

A Move is defined in a [[Path]] and provides an override mechanism for other [[Path]]s.

Each Move has the following parameters:
* select: The name of the target [[Path]] to modify
* reflect: Reflect along the Y axis all Moves/[[Movement]]s in the target Path
* hands: Change the handhold for all Moves/[[Movement]]s in the target Path
  * Only make sense if target [[Path]] contains a single [[Movement]]/Move
* beats: Change the number of beats for each [[Movement]]/Move in the [[Path]]
  * Only make sense if target [[Path]] contains a single [[Movement]]/Move
* scaleX: Scale the end X coordinates of Moves/Movements in the target [[Path]]
* scaleY: Scale the end Y coordinates of Moves/Movements in the target [[Path]]
* offsetX: Offset (add this value) the end X coordinates of the Moves/[[Movement]]s in the target [[Path]]
* offsetY: Offset (add this value) the end Y coordinates of the Moves/[[Movement]]s in the target [[Path]]