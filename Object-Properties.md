The main issue to resolve is the distinction between properties that act upon other objects, and those that act on themselves.

For example, an object might Replicate itself, akin to ActivInspire’s drag-a-copy. (This could be done by adding an object to a Palette, which automatically gives this ability.) Or it might replicate other objects passed to it.

An object with Bounce – does it cause other objects to bounce, or does it bounce itself?

Launchers & Motors – one gives velocity to other objects, one gives velocity to itself.

Position – one positions itself (??) one positions others.

## 5.1	Default Properties
These properties are assigned to every object.
* X,Y – position on the board – this is where the ORIGIN of the object is displayed
* OffsetX, OffsetY – the different between the ORIGIN and the actual display position of the object. 
* Z – Overlap order within the LAYER.
* Layer – each board has one or more LAYERS. Any layer can be LOCKED so that the items on it cannot be moved by the user.
* Visibility flag – whether the object is displayed
* Name / ID – identifier, internal and friendly name for interaction
* Scaling – how large they appear – for x and y directions
* Rotation – the angle to display them – rotate in all dimensions?
* A pointer to parent and child objects – objects can be chained/grouped together.

### 5.1.1	Origin
Every object has an Origin – this is a point used for determining various calculations for the object. It’s the point about which the object rotates.

## 5.2	Tool Object Properties
These properties are assigned to individual tool object properties
* Colour(s) – lines and fills have a colour.
* Thickness – how thick lines/outlines/pen strokes are.

## 5.3	Group Object Properties
When objects are grouped, a Group Object is created which acts as the parent of all of them. This object has certain properties which either overrule or set the baseline for objects’ individual properties:
* X,Y Position – baseline, so other objects maintain their relative position.
* Rotation – baseline, so other objects maintain their current rotation.
* Layer & Z order – a Group object has its own layer and z order – or none?? – while child objects maintain their own layer and z-order (allowing similar “reveal” tricks to those in ActivInspire).
* Scale – baseline, so other object maintain their relative scale.
* Transparency – Overrule.
* Name/ID – has its own identifier
* Visibility – if invisible, this only overrules child objects set to visible.

## 5.4	Tags
All objects can be assigned one or more keywords, which can be used for effect triggers.

## 5.5	Position
Objects have this property by default. It allows the positioning of the object.

An object can be picked up by clicking on it, moving it with the mouse, and dropped by releasing the mouse button.

Or new values can be entered manually for X and Y.

### 5.5.1	Position Details and Parameters
This is a property by DEFAULT and PERMANENT (cannot be removed).
•	Position (x,y vector) – physical location on screen
•	PagePosition (x,y vector) – physical location on BOARD (can be off board)
•	Z Order  - whether it appears above or below other objects on the SAME LAYER
•	Layer – which layer the object appears on.
•	Grabbed – whether it’s held by the mouse or not – possibly elevate this to Object?

## 5.6	Movement
This is a property by DEFAULT (but can be deleted to prevent movement).

Need to add restrictions, so will only move horizontally or vertically.
•	Velocity (x,y vector) – the velocity vector the object is currently moving in
•	Direction – the direction the object faces. A normalised vector of the last non-zero Velocity vector.
•	Max. speed – restriction on how fast the object can move (when not being dragged by the mouse).

## 5.7	Rotation

## 5.8	Solid
Objects with the Solid property cannot overlap if they are on the same layer, regardless of their Z value (order within the layer).

Both objects must be solid for this interaction to be valid. However, objects WITHOUT this property can still interact with the edges of the Board (e.g. Bouncing off them).

Partly equivalent to “Can block” in ActivInspire, although that only requires one object to have the Can Block setting – then all other objects are thus restricted.

Possible merge with Bounce?

Only if both objects are Solid (edge of the Board is solid or a Destructor, destroying any objects leaving it) will this feature come into play. In addition, the resultant interaction relies on a Reaction setting:
•	Stop & Stop – both objects stop.
•	Bounce & Bounce – both objects bounce off each other.
•	Stop & Bounce – the bouncing object bounces.
	1st Object
	Stop	Bounce
2nd Object	Stop	1 & 2 stop	1 bounces off 2
	Bounce	2 bounces off 1	1 & 2 bounce

Objects without Movement Property are automatically set to Stop. – Would it therefore make more sense to add this to the Movement Property? Something with movement by default will Stop, but can be set to Bounce. Anything without movement is automatically Stop. BUT still need the Solid setting…

Perhaps there should be an Elasticity setting too, which controls how much acceleration a bouncing object receives when it bounces. This could replace the Stop/Bounce setting. A high elasticity with no movement property would give a colliding object some increased velocity. Objects would only stop dead on impact if the friction setting of the object behind them was high. So all moving objects would potentially bounce.

## 5.9	Bounce
Causes objects to bounce? Or bounces off objects? Or both?

The issue seems to be – does the property make the object behave in that way, or make other objects behave in some way? Do you create a rubber band wall? Or create objects that bounce off walls? Guess it depends which bit is rubber.

Unless the default for such “physics” is the bounce, and an object must be made “sticky” to hit an object, or be hit by one, and for the two to end up stopped dead at the point of impact.

Merge with Solid?

### 5.9.1	On Collision
What if the Movement property has an On Collision setting? This requires the Collider and Collidee to be Solid. SFML book has a “Collidable” component, and uses a Collision System class, requiring Position and Collidable components from those that use it.

It could be:
•	Stop – object stops dead
•	Bounce – object bounces
•	

## 5.10	Hunt
An object with Hunt will, if able to Move, move towards a target object (specifically its Origin).
If it can only Rotate, it will turn to face its target (effectively treat the target as “magnetic north”).

## 5.11	Gravity affected
Objects with this property are affected by Gravity, if it is active on the current Board.

## 5.12	Gravity Field
Exerts a gravity field. A direction objects that are Gravity Affected will move in.

## 5.13	Numerical Value Property
Objects with this property can have a number of values assigned to them, with different descriptions.

Example: Weight(kg) = 30; Height(cm) = 75

Objects can also be assigned to “measure” a particular value with the Accumulator property. Any objects placed on top of them will, if that value exists, be added together. 

This is akin to the Custom field in database software like Music Collector. A bunch of objects can all be assigned a “Weight” value. Then, when those objects are placed on an object that can “measure” “Weight”, the total weight is returned (HOW?).

### 5.13.1	Numerical Value Attributes
•	Description – is displayed in the property, and used as an identifier (so all descriptions must be unique).
•	Value – a numerical value (LIMITS?) is given. This can be positive, negative, and be a decimal.

### 5.13.2	Numerical Value Manager
A Numerical Value Manager is used to coordinate the different value types. It stores a list of all descriptions used by all objects with the Numerical Value property, making this list available to other properties, as well as shortcuts to assign existing properties to other objects.
E.g. An object is assigned the Numerical Value property. The Description is set to “Weight (kg)”, and a value of 5 assigned.

The Numerical Value Manager checks that this description is not already in existence. It is not, so it stores this description and creates a shortcut property called “Weight (kg)”.

Another object is assigned the shortcut property “Weight (kg)”.

Another object is assigned the Numerical Value property, and the description is also set to “Weight (kg)” As the Numerical Value Manager recognises this description, it does not store it again.

### 5.13.3	Uses
•	Weight, Size, Cost

### 5.13.4	Expansion
Should be a way to link different Numerical Value properties, such as “Weight (kg)”, “Weight (g)” and “Weight (lb)”. This would require a multiplier and constant to convert between them.

## 5.14	Accumulators
An object with the Accumulator property will count up something.

It can use existing values (such as height, width, or the total number of objects – an option determines whether grouped objects are treated as one or multiple).

It can the number of times something happens (e.g. times it has been clicked; times an object has passed across it)

It can count a Numerical Value, via a list from the Numerical Value Manager.

### 5.14.1	Accumulator attributes and tools
•	Display total – whether and how to show the total
o	Show value description (“Weight (kg) :”) or a custom label (inc. blank).
o	Show value or not.
•	Reset – set the counter back to zero.
•	What to do with objects that don’t have that value
o	Either accept as zero, or report as a problem / automatically out of the range.
•	What to do if the total hits a range or value
o	Continue processing further properties
o	Prevent further properties from being processed
o	Skip next X properties
o	The message to be displayed (“Too many objects in the container!”; “This object is too heavy!”; “This object will not fit!”)

## 5.15	Containers
An object set as a container can “hold” other objects.
Objects dragged onto a container object are removed from the screen and “stored” in the container object. While contained, some components of objects are inert:
•	Self-destruct will still work.
•	Duplicators will not work.
•	Motors will not work.
Dragging from the container will remove an item from the container.
•	By default, this will remove the last object put in (LIFO – a Stack)
•	Can be set to remove the first object (FIFO – a Queue)
•	Can be set to remove an object at random.
Objects can be shuffled in the container.
The contents can be viewed – they will be shown in their current “order”, based on the current setting (LIFO or FIFO). Shuffling permanently changes the order.
Objects can be scattered from the container – the entire contents are emptied in random locations on the screen. IMPORTANT, the z value of each object would also need to be changed, as well as x & y, to disguise the order. Option – to keep the z order the same? Or to set it to the order the object is removed?

### 5.15.1	Container Attributes and Tools
•	Hide / Show objects – Hide by default, otherwise objects remain on the object wherever they were placed.
•	View contents – displays the objects in the container as a list. Allows the changing of the order, by drag and drop, alphabetical, random and other options such as “size”.
•	Empty – clears the contents of objects, placing them on the board.
•	Randomise/shuffle – randomly orders the contents (without having to view the contents, so the order is unknown).
•	LIFO/FIFO – determines whether objects are removed from the top or bottom of the list.

### 5.15.2	Working in conjunction with Accumulator
If an object has Container and Accumulator, the Accumulator should be processed first (placed higher in the Properties list). This enables the container to have a limit:
•	The accumulator measures a property such as Count, Weight or Size.
•	When the limit is reached, the Accumulator does not process the Container object
o	# items – places a maximum number of items that can be contained
o	Item size – places a limit on the size of an object
o	Total size – places an overall limit on total size of all objects.
•	Take no size as: (determines how to deal with an object with no set size).
o	Zero
o	Infinite
If a container can be placed inside another container. How would limits apply?

## 5.16	Replicators
An object with the Replicator property will make a copy of any object placed on top of it.
1.	Object intersects with the replicators “hotzone”.
2.	Is this Object part of a group? If so, the entire group of objects should be replicated.
3.	The object/object group is RECORDed by the replicator.
4.	If the replicator is set to AUTO, the object is replicated as many times as the replicator is set for, and the object record is noted as being COMPLETE
5.	Once the object moves away (is no longer intersecting with the hotzone), the RECORD is removed.
6.	While intersecting, if the replicators REPLICATE button is pressed, as many copies as set are produced.
7.	What about the copies?
a.	The replicator has a choice:
i.	Leave in situ, but add to the record as COMPLETE, so they don’t get auto duplicated.
ii.	Pass the copies to another Property, such as a Positioner.
8.	Timer – if a timer is set, all objects still in the zone are replicated when the timer reaches zero, regardless of their COMPLETE status.

## 5.17	Positioner
A positioner property will place an object somewhere on the Board.
•	Place at specific coordinates.
•	Place within a zone
o	Randomly within the ZONE
o	Filling the zone from left to right/top to bottom

## 5.18	Launchers & Motors
A Launcher applies a one-time force to an object. It can act upon multiple objects passed to it. This is like a "flick".
A Motor is fixed to an object and provides a particular acceleration up to a set maximum speed.

### 5.18.1	Launcher
This will apply a velocity to an object passed to it.
•	The vector can be specified or random, either in both axes or differently for each, meaning:
o	Random in both x and y directions.
o	Random in x and specified in y OR vice-versa.
o	Specified in both x and y.

### 5.18.2	Motor – Sub-Property
A Motor alters a variable of the object it is assigned to over time.
Specifically, it continues “motion” in the current direction of that variable.
•	A turning object will continue to turn.
•	A moving object will continue to move.
Would be nice to get this working for any value (rather than have separate motor types for moving and turning) – attach it to the x and y part of an object’s position, and the object will move. Attach it to the angle property, and it will rotate about the object’s Origin.
•	Direction vector – a normalised vector showing the current direction the object is travelling in. This would only apply to a vector value, with two parts (x and y), not to an angle. Could this apply to anything other than position??
•	Acceleration – how slowly the object builds up to its speed. The opposite of friction, which decelerates.
•	Max Speed – the object’s target speed. This cannot be exceeded. Should this be controlled by the Movement property rather than the motor?
•	Speed – counter being added to by acceleration. This can also be set to Constant speed, which means the object just moves/rotates at that rate, which disables acceleration. For movement, the Direction vector is multiplied by this value and added to the object’s current position vector.
o	A speed of 5 applied to an angle might mean 5 degrees per second (so an anticlockwise spin). Negative values would reverse the direction (clockwise). This would ignore the direction vector.
o	A speed of 5 applied to a position (both x & y) would use the direction vector to calculate a new position.
•	Always on or not:
o	Always on: The motor is always applied.
o	Pulse: "pushes" the object:
	after a period of time, or
	when the object falls below a particular speed.

#### 5.18.2.1	PropulsionMotor class
In Prototype 1, the PropulsionMotor class has these variables:
•	Type
o	Constant (default) – the motor is always on. The object can still be moved by the mouse and accelerated by a “flick”.
o	TimePulse – the motor turns at regular intervals
o	MinSpeedPulse – the motor turns on when the speed drops below a threshold.
•	Magnitude – how much “oomph” the motor puts into the velocity OR the velocity the motor sets. This variable is shared between the two settings.
•	Counter – an internal counter for the TimePulse
•	PulseSetting – if TimePulse, this is the delay between pulses. If a MinSpeedPulse, this is the speed threshold that turns on the motor.
•	Accelerate – a Boolean to determine whether Magnitude is an exact speed to set the Object or an acceleration amount.
Acceleration fix:
1.	Calculate magnitude of current velocity.
2.	Increase magnitude by acceleration.
3.	Normalise velocity vector.
4.	Multiply normalised vector by increased magnitude.
Possible revisions:
•	A Duration setting determines how long the motor is switched on for, when a Pulse type is set. Once the duration is over, the Counter is set to zero. OR the counter can be used for on and off, with another setting controlling the motor’s state.
•	On/Off setting, for use with Duration above, and also a simple switch for user-control.
•	Need an initial direction, otherwise the object doesn’t move until given a “kick”.
•	Are there 2 types of propulsion motor? One that keeps an object moving in the current direction, and one that propels along a specified vector? Or one that is applied to x and y directions separately?

### 5.18.3	Spawner
Like a launcher, this also holds a copy of an object which it replicates and sends off into the world, possibly with some random elements (colour, size, rotation).

## 5.19	Randomizer
Return 1..x values between LOW and HIGH, either integers or floats, positive, negative or either.
•	Low
•	High
•	Allow zero or not
•	Weighted towards positive / negative / specific subsets.
The Randomizer can be linked to the Positioner to provide random locations on the board, or a random vector for the Launcher.

### 5.19.1	Positioner, Launcher and Randomizer – how they might work together
An object can have multiple components assigned, which act as a conveyor belt.
It applies the methods of each component in turn. So, if it needs to act upon another object, it will apply the effects of each component in turn. If, say, it had Duplicater-Positioner-Launcher, it would duplicate an object, place it, then launch it in a particular direction.
The positioner has a number of settings:
•	Zone – the boundaries to place the object.
o	4 values to be specified (top left and bottom right, or top left, width and height).
o	Default is the entire screen, but can be set to the whole "board" or a smaller subset.
•	Type of placement
o	Specific coordinates – 2 values to be specified.
o	Filling up zone, from left to right and top to bottom (or top to bottom and left to right).
o	Randomly (any coordinate that keeps the whole object within the zone or, failing that, keeps its "origin" within the zone. This requires the Randomizer sub-component.
Once the positioner has placed the object, it is passed to the Launcher, which then "flicks" it based on its settings:
•	X direction - randomizer or specific
•	Y direction - randomizer or specific

## 5.20	Tracer
A tracer is a point assigned to an object. When active, it draws a continual line with a specified pen (i.e. thickness, colour, transparency) to trace out the loci of that object.
The resulting drawing object is a separate object from its originator.
Can be used to simulate a compass.

## 5.21	Deleter
Effectively, the recycling bin, but this means you can have custom bins and more than one.
Anything dragged into its "zone" is deleted (or moved into temporary storage).
Can be set to immediately delete, or act as a container with fixed capacity storage (to "undo" accidental deletions), with First In First Deleted. (If it was unlimited storage, it might as well be a normal container.)
A grouped item counts as "one" deleted object.

## 5.22	Self-Destruct
Like the deleter, except this applies to the object itself.
An object can be set to self-destruct (i.e. delete itself) based on a number of parameters:
•	Timer - will delete after a certain time has passed. - Randomizer allowed
•	Position - will delete if it reaches a certain zone on the screen. - Randomizer allowed
•	Probability - will delete if a probability calculation succeeds.

## 5.23	Friction – Board Property
Any object on this board can “slide” and will come to rest dependent on this setting.
