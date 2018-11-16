#### Point class
private attibutes
```C++
int x;       
int y;
```
constructors
```C++
Point();
Point(int x, int y)
```
getters for x and y
```C++
int getX();
int getY();
```
A function to draw it on location (x, y)
```C++
void draw();
```
in this function, we use OpenGL library to draw a single point.</br>
A function to reset the coordinate
```C++
void reset(int x, int y);
```
#### IShape interface
all shape(lines, circles ...) will inherits from this class, until now, it just has a virtual function:
```C++
virtual void draw()
```
#### Line class
