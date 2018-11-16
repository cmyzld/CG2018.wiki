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
