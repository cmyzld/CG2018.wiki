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