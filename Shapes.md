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

#### IShape interface
all shape(lines, circles ...) will inherits from this class, until now, it just has a virtual function:
```C++
virtual void draw()
```
#### Line class
