**IMPLEMENTATION SPECIFIC**

Each Dancer performs a Call by following a predefined Path from their current Position and Direction within a Formation.

A Path consists of a sequential list of one or more [[Movement]]s or [[Move]]s.

A Path can have an optional 'name', used by [[Move]]s to 'select' a target Path. 

**NOTE**: A Path with a 'name' is reusable across Calls