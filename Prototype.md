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

RED: One object has the Bounce property but no Motor, so can be manually “flicked” around the board. – DONE

YELLOW: One object has a Motor Sub-Property. This object should stop when it hits the Board edge. DONE

GREEN: One object has a Motor Sub-Property and a Bounce Property. This object should rebound from the Board edge and continue moving. DONE

BLUE: One object has a Motor Property set to Pulse, and a Bounce Property. – DONE

## 11.2	Stage 2
Which of these should be in stage 2?

* Rectangular objects as well as circles are possible.
* Two layers – objects can be moved between layers.
* Different frictions can be applied, and objects on layers above react to frictions on layers below.
* Objects can be grouped, but retain their separate layer setting.
* When grouped, some properties are combined, some are retained by their respective objects, and some are superseded by the “lead” object.
* An object can be replicated and, if a group, all objects are duplicated.
* Objects can bounce off each other (resolve the Bounce/Solid/Elasticity setting).

1. Some rectangular objects are created, but are placed on a lower layer.
2. The circular objects from stage 1 are on an upper layer.
3. The upper layer objects can bounce off each other, but not bounce off any rectangular object on the lower layer.
4. The rectangles have a Friction property, which affects objects on the upper layer - some cause an object to stop altogether.
5. Bounce in MovementProperty is expanded to other possible reactions to the board edge. Each edge has a Stop, Slide, Bounce, Warp or NoReaction setting. Stop means the object stops dead. Slide means its velocity in that direction only stops (causing it to possibly slide along the boundary if it still has velocity in the other dimension). Bounce means it bounces (as it currently works). Warp means the object appears on the opposite side (a la Pacman - NOT a Wraparound, like Combat - the object won't appear on the opposite side until it has completely disappeared from the original side). NoReaction means the object effectively keeps moving.