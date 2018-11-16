#### 1. ToolBar 
ToolBar extends from QToolBar class, it creates and adds three QAction objects:
```C++
    m_Line = new QAction(QIcon(":/images/line.png"), nullptr,this);
    m_Circle = new QAction(QIcon(":/images/circle.png"), nullptr, this);
    m_Oval = new QAction(QIcon(":/images/oval.png"), nullptr, this);
    this->addAction(m_Line);
    this->addAction(m_Circle);
    this->addAction(m_Oval);
```
Then, use connect function to connect a signal(event) and a slot(actually a function to handle this event):
```C++
    connect(m_Line, SIGNAL(triggered()), this, SLOT(onLineClicked()));
    connect(m_Circle, SIGNAL(triggered()), this, SLOT(onCircleClicked()));
    connect(m_Oval, SIGNAL(triggered()), this, SLOT(onOvalClicked()));
```