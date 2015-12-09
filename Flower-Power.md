***
### Properties (variables)
***


**Size** – 20 (square)

**Image**– kitten_icon.png

**Speed**– 4

**Location** – x, y (integers) (start off screen so user can’t see it)

**Direction** – left, right, up, down (string)

**okFire** – true or false (start true) 


***
### Behaviours (actions)
***

**Fire** (space bar pressed and okFire true)
* Set flower x and y to hero x and y.
* Set okFire to false

**Move** 
* Use direction and adjust either x or y based on position

**Collide with wall**
* If flower x < 0 or flower x > screen width or flower y < 0 or flower y > screen height
    * Set flower x and y off screen
    * Set okFire to true

**Collide with monster**
* If distance to monster less than 40 pixels
    * Draw monster with kitten image.
    * Set flower x and y off screen
    * Set okFire to true




