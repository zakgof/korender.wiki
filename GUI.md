Korender supports basic on-screen rendering of texts and images. They can react to touch events (mouse events on desktop) so they can work as basic widgets.

Elements can be positioned on screen using containers - columns and rows - and fillers. Filler consumes the rest of the available horizontal space in a row, or vertical space in a column. If multiple fillers appear in a container, they share the available space equally. 

````kotlin
Frame {
    Gui {
        Row {
            Text(text = "LEFT TOP", id = "lt", fontResource = "/ubuntu.ttf", height = 30, color = Color(0xFFFF8888))
            Filler
            Text(text = "RIGHT TOP", id = "rt", fontResource = "/ubuntu.ttf", height = 30, color = Color(0xFFFF8888))
        }
        Filler
        Row {
            Filler
            Image(imageResource = "/bottom.png", width = 100, height = 100)
            Filler
        }
    }
}
````
In the above example, the text "LEFT TOP" appears in the left top corner, and the text "RIGHT TOP" appears in the right top corner; in the bottom of the screen the image "/bottom.png" from classpath is rendered, centered horizontally.