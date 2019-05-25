A set of basic tools allows the creation of vector images, lines and importing of text, bitmap images, etc.

A tool can be customised and added to the Palette or the Screen. In this way, a particular pen type, etc., can be selected without having to mess with loads of settings during use.

E.g. set up a thick orange highlighter, or a thin red straight line tool. These are added to the screen as "buttons" or to the palette (where they can be selected or dragged to the screen).

## 4.1	Pen Tool
Most likely will need to be different to a “freeform” line tool. The pen tool can produce “word” and “sentences” that will need to be treated differently to general shapes, I think??

Such creations need intelligent grouping. Ideally, words and sentences are easily joined and separated.

* ActivInspire tends to create objects for each continuous use of the pen tool, as long as the objects are in close proximity.
* SmartBoard software used to create objects for each continuous use of the pen tool, but this was easily “tricked” by manipulating the hardware pen tray that the pen had been returned and removed. In this way, e.g., an algebraic expression could be broken up into terms while being written.

Furthermore, annotations on top of such text should be intelligently “added” to the text (similar rules should apply to typed text). So a highlight remains with the word as the word is moved.

## 4.2	Eraser
The eraser can erase pen annotations. Can it also erase parts of Shape objects? E.g. deleting lines?

## 4.3	Line Tool
Creates a line object:
* Straight (inc. constrain to horizontal or vertical), arc, freehand
* Solid or dotted styles
* Thickness
* Colour (single colour only)
* Transparency (highlighter)
* Different ends, set for each end (e.g. arrow heads, arrow feathers, empty). The ends are displayed left to right to show the order of the ends, start to finish. So an arrow with feathers on left and point on right will have feathers on the start point and arrow at the end point.
* Square or rounded corners (for high thickness levels)
* Stretchy or Fixed? – in ActivInspire, the Connector tool creates lines that are anchored between objects so that, instead of moving when an object is moved, they stretch. 

Drawing a closed shape does what? Create a Shape object.
## 4.3.1	Line tool versus pen tool
Is it possible for this to act as a pen, as well as for lines?? Or would we need a separate pen tool? ActivInspire: the freeform line tool draws a series of line segments. If the object forms a closed shape (with no “dangling” lines), it fills the shape automatically. The pen tool draws a series of overlapping filled circles to create a smoother annotation. The erase tool can erase pen tool circles, but not line segments. The line segments can be edited by adjusting the underlining points. When scaled, pen annotations change thickness too. Line shapes do not.

## 4.4	Shape Tool
Related to Line tool Creates a shape object. Each shape object has:
* Line thickness, including zero, along with the same settings as the line tool.
* Fill colour, including gradient styles and textures.
* Transparency

### 4.4.1	Polygonal
A series of points joined by straight lines. The points can be edited and constrained to create particular polygons.
*	Triangle – three points - Force right angle, isosceles or equilateral.
*	Square – one point and a dimension generate the square.
*	Rectangle – two points defining the diagonal.
*	Rhombus – two points defining one side.
*	Parallelogram – 3 points defining two adjacent sides.
*	Arrowhead – 3 points defining two adjacent sides.
*	Trapezium – 4 points, defining two opposite sides.
*	Regular Polygon – 2 points defining the length of side, plus the number of sides. (So can also create equilateral triangle and square.)

### 4.4.2	Elliptical
Shapes defined by radii. Can be set to a circle or an ellipse. Can also be set to a part circle (quarter, semi, three-quarter, or an % in between).
*	Circle – a radius
*	Ellipse – two radii
*	Part circle – a radius, 2 angles for each “arm”

## 4.5	Fill Tool
The ol’ bucket o’ paint can fill in closed areas of lines, pen annotations and change existing colours.
Fills can be:
* Solid
* Gradient (2 or more colours)
* Patterned / images ???

As with colour, the transparency setting is available for this too.

## 4.6	Slice/Glue Tool
The ability to slice apart an object into two or join two into one would be good.

## 4.7	Text Tool
Creates a text object.

A text object is a block of text, which can include:
*	Multiple paragraphs.
*	Bullets or numbered points.
*	Different styles, decorations and colours.
*	Different fonts and sizes.
*	A background colour (or none).
*	A transparency level.
*	An outline (with similar settings to a line object).

So a “text object” is probably a collection of text objects, on a low level.

However, it should also be able to contain annotation – see below.

### 4.7.1	Text Edits
Editing text, such as highlights, should be automatically attached to the text, so that if the text moves the highlights move with it. In this way, a text object should grow to join with annotations.

This could be done with a (on by default) property that automatically groups with any object overlapping it. So, highlights and pen marks are automatically grouped.

### 4.7.2	Text Frames
ActivInspire has a slightly irritating text frame. When first typing, the frame expands to contain the text. Subsequent edits stick to that frame size, so it must be manually expanded to accommodate if you want to avoid word wrapping.

Instead, make the “expand frame” drag point into a toggle that switches between locked and unlocked. When unlocked, the frame still expands when new content is added. When locked, it must be manually dragged to alter the text flow and avoid automatic word wrapping.

### 4.7.3	Text Selection
In ActivInspire, double clicking existing text switches to edit mode. This also adds a toolbar to the top of the screen and pushes everything downwards in a jarring visual effect. Once in edit mode, double clicking will select a word and triple clicking selects a line. Click and drag selects multiple lines. Dragging on selected text produces a duplicate object of that text.

Possible alternative: Click to select a section of text. The entire frame is surrounded by a frame.
 
While selected, hovering over individual words will make them highlight in some way.
 
Clicking on a highlighted word selects that word.

Different tools might then be enacted upon the word – e.g. copying it, removing it from the frame into its own, etc.

## 4.8	Table tool
To draw out tables really easily. Mainly visual – does not have Excel or Word-like properties.

The resulting cells can store an object, which will move with the table. If too large for a cell, the overhanging parts will be hidden (meaning the cells are draw from left to right, top to bottom).

When active:

Click and drag out a rectangle. The table sets up a particular number of rows and columns by default, which grow as the table grows.

Columns and rows can be added/removed in two ways – either adding/removing ones on/from the existing table, or changing the size of divisions on the existing table (size doesn’t change).

Individual rows / columns can be resized manually.

## 4.9	Undo/Redo
It has to be possible to reverse changes and reapply changes.

## 4.10	Other tools
There needs to be options for clearing the page, etc. too, as well as general colour and thickness settings.