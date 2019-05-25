The SFML book examples give the following structure:
* Entities (here, Board Objects) are fairly simple structures.
* They are linked with individual Components (here, Properties) in std::unordered_maps.
* To move an entity, it is linked to a Position Component and a Movement Component.
* None of these things “own” each other – they are all linked through map containers.
* Another class, S_Movement, is responsible for actual movement calculations. It is set up so that any entity using it must have both Position and Movement components.
* Each member function gets a pointer to each component (by using Entity designation) and performs the necessary calculations, affecting each component as required.
* To render, another system, S_Renderer, uses the Position component for each entity (as well as others, such as Drawable / Spritesheet components) to draw the entity where required.

## 11.1	Stage 1
All objects are circular shapes. DONE – though the physical shape is currently drawn by the Object class.

The Board is finite in size. It has the Friction Property set low, so that objects can “skate”. DONE – although the Board object itself doesn’t actually exist.

All objects have the Position & Movement Properties. – DONE – the interaction between these and the Mouse cursor is controlled by a managing class, SysMovement.

RED: One object has the Bounce property but no Motor, so can be manually “flicked” around the board. – DONE – currently, all objects are doing this.

YELLOW: One object has a Motor Sub-Property. This object should stop when it hits the Board edge. – might reevaluate the Bounce behaviour. TO TEST

GREEN: One object has a Motor Sub-Property and a Bounce Property. This object should rebound from the Board edge and continue moving. DONE – the Motor is an object that can be optionally created within the MovementProperty object.

BLUE: One object has a Motor Property set to Pulse, and a Bounce Property. – TO TEST

MOTOR – created a PropulsionMotor class, which is created within the MovementProperty class. The constant motor is working, along with Pulse set to a time factor. But it slows down too quickly, so might be nice to add a feature where, instead of a one-off pulse, it actually *runs* for a period of time too. Acceleration (along with min speed pulse – might be related) isn’t working – need to review how acceleration should be implemented.

## 11.2	Stage 2
The Board object is defined and implemented.

Two layers – objects can be moved between layers.

Different frictions can be applied, and objects on layers above react to frictions on layers below.

Objects can be grouped, but retain their separate layer setting.

When grouped, some properties are combined, some are retained by their respective objects, and some are superseded by the “lead” object.

An object can be replicated and, if a group, all objects are duplicated.

Objects can bounce off each other (resolve the Bounce/Solid/Elasticity setting).