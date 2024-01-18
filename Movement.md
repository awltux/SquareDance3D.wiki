**IMPLEMENTATION SPECIFIC**

A Movement is defined within a [[Path]] and declares how a [[Dancer]] should move from point A to point B.

**Each Movement is relative** to the [[Dancer]]s last Position and Direction.

Each Movement can be adapted by using a [[Move]]

Each Movement includes:
* **Transition Curve**: Moves the dancer along a curve. 
  * Dancer faces along the direction of the 'Transition Curve' unless 'Direction Curve' is defined
* **Direction Curve** [**Optional**]: Overrides the direction that the Dancer faces
  * Dancer faces along the direction of the 'Direction Curve'
* Hands: The type of handhold the dancer should perform.
* Beats: How many beats the Movement takes to perform

 