# Paths

http://doc.qt.io/qt-4.8/qpainterpath.html

http://doc.qt.io/qt-4.8/qpainterpathstroker.html


http://doc.qt.io/qt-4.8/qgraphicspathitem.html


# diagramscene

```python
view = mainWindow.view
scene = view.scene()

tedit = QtGui.QLineEdit()
tedit.show()


def onTextEdited(text):
    try:
        item = scene.selectedItems()[0]
        if isinstance(item, DiagramItem):
            nitem = item.nameItem
            nitem.setPlainText(text)
    except IndexError:
        pass

tedit.textChanged.connect(onTextEdited)
# tedit.textChanged.disconnect(onTextEdited)


def onSelectionChanged():
    try:
        item = scene.selectedItems()[0]
        if isinstance(item, DiagramItem):
            nitem = item.nameItem
            tedit.setText(nitem.toPlainText())
    except IndexError:
        tedit.setText('')

scene.selectionChanged.connect(onSelectionChanged)
# scene.selectionChanged.disconnect(onSelectionChanged)
```