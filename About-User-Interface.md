#### 1. ToolBar 
ToolBar extends from QToolBar class, it creates and adds three QAction objects:
```C++
  m_Line = new QAction(QIcon(":/images/line.png"), nullptr,this);
  this->addAction(m_Line);
```
Then, use connect function to connect a signal(event) and a slot(actually a function to handle this event):
```C++
  connect(m_Line, SIGNAL(triggered()), this, SLOT(onLineClicked()));
```
Then, when we push m_Line action in the toolBar, it will trigger a *triggered()* signal, then *onLineClicked()* function will be executed next. Until now, I add three QAction *m_Line, m_Circle, m_Oval* to the toolbar. I use these to change the draw mode(a global variable defined in common.cpp).


---
#### 2. PaintWidget
This class inherits from QOpenGLWidget class, it represent the area we draw all our objects.</br>
Override the following functions</br>
```C++
  void initializeGL();
  void paintGL();
  void resizeGL(int w, int h);
```
Whenever need to redraw some objects, call 
```C++
  updateGL()
```
And draw a pixel as following
```C++
  glBegin(GL_POINTS);
  glColor3f(0.0, 0.0, 0.0);  //black color
  glVertex2i(x, y);
  glEnd();
```
We also need to track the mouse events(press, move and release), to do this, implement the following functions
```C++
  void mousePressEvent(QMouseEvent *event);
  void mouseMoveEvent(QMouseEvent *event);
  void mouseReleaseEvent(QMouseEvent * event);
```