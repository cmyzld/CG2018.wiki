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
Then, when we push m_Line action in the toolBar, it will trigger a *triggered()* signal, then *onLineClicked()* function will be executed next. Until now, I add three QAction *m_Line, m_Circle, m_Oval* to the toolbar. I use these to change the draw mode.


---
#### 2. PaintWidget
This class inherits from QOpenGLWidget class, it represent the area we draw all our objects.</br>
