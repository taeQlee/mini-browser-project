# mini-browser-project
Building a web browser from scratch with python, all by myself.

## Class diagrams

Source: [7_5_BrowserChrome.py](7_Handling_Buttons_and_Links/7_5_BrowserChrome.py).

Type aliases used in the diagrams:

```text
Node        = Element | Text
Selector    = TagSelector | DescendantSelector
DrawCommand = DrawRect | DrawText | DrawLine | DrawOutline
Number      = int | float
```

### Browser, tabs, and chrome

```mermaid
classDiagram
    direction TB

    class Browser {
        +tabs : List~Tab~
        +active_tab : Optional~Tab~
        +window : Tk
        +canvas : Canvas
        +chrome : Chrome
        +new_tab(url : URL) None
        +draw() None
        +handle_down(e : Event) None
        +handle_click(e : Event) None
    }

    class Chrome {
        +browser : Browser
        +font : Font
        +font_height : Number
        +padding : int
        +tabbar_top : Number
        +tabbar_bottom : Number
        +newtab_rect : Rect
        +bottom : Number
        +paint() List~DrawCommand~
        +tab_rect(i : int) Rect
        +click(x : Number, y : Number) None
    }

    class Tab {
        +scroll : Number
        +tab_height : Number
        +url : URL
        +nodes : Element
        +document : DocumentLayout
        +display_list : List~DrawCommand~
        +load(url : URL) None
        +draw(canvas : Canvas, offset : Number) None
        +scrolldown() None
        +click(x : Number, y : Number) None
    }

    class URL {
        +scheme : str
        +host : str
        +port : int
        +path : str
        +request() str
        +resolve(url : str) URL
    }

    Browser "1" *-- "1" Chrome : chrome
    Chrome --> Browser : browser
    Browser "1" *-- "0..*" Tab : tabs
    Browser --> "0..1" Tab : active_tab
    Tab --> URL : url
    Tab --> Element : nodes
    Tab --> DocumentLayout : document
    Chrome --> Rect : newtab_rect
```

### HTML, CSS, and DOM

```mermaid
classDiagram
    direction TB

    class HTMLParser {
        +body : str
        +unfinished : List~Element~
        +HEAD_TAGS : List~str~$
        +parse() Element
        +add_text(text : str) None
        +implicit_tags(tag : Optional~str~) None
        +add_tag(tag : str) None
        +get_attributes(text : str) tuple
        +finish() Element
    }

    class Element {
        +tag : str
        +attributes : dict
        +parent : Optional~Element~
        +children : List~Node~
        +style : dict
    }

    class Text {
        +text : str
        +parent : Element
        +children : List~Node~
        +style : dict
    }

    class CSSParser {
        +s : str
        +i : int
        +parse() List~tuple~
        +whitespace() None
        +selector() Selector
        +word() str
        +literal(literal : str) None
        +body() dict
        +pair() tuple
        +ignore_until(chars : List~str~) Optional~str~
    }

    class TagSelector {
        +tag : str
        +priority : int
        +matches(node : Node) bool
    }

    class DescendantSelector {
        +ancestor : Selector
        +descendant : Selector
        +priority : int
        +matches(node : Node) bool
    }

    Tab ..> HTMLParser : creates and uses
    Tab ..> CSSParser : creates and uses
    HTMLParser ..> Element : creates
    HTMLParser ..> Text : creates

    Element *-- "0..*" Element : children
    Element *-- "0..*" Text : children
    Element --> "0..1" Element : parent
    Text --> Element : parent

    CSSParser ..> TagSelector : creates
    CSSParser ..> DescendantSelector : creates
    DescendantSelector --> TagSelector : ancestor or descendant
    DescendantSelector --> DescendantSelector : ancestor or descendant
```

### Layout tree

```mermaid
classDiagram
    direction TB

    class DocumentLayout {
        +node : Element
        +parent : None
        +children : List~BlockLayout~
        +x : Number
        +y : Number
        +width : Number
        +height : Number
        +layout() None
        +paint() List~DrawCommand~
    }

    class BlockLayout {
        +node : Node
        +parent : DocumentLayout | BlockLayout
        +previous : Optional~BlockLayout~
        +children : List~BlockLayout | LineLayout~
        +x : Number
        +y : Number
        +width : Number
        +height : Number
        +cursor_x : Number
        +layout() None
        +layout_mode() str
        +new_line() None
        +recurse(node : Node) None
        +word(node : Text, word : str) None
        +paint() List~DrawCommand~
        +self_rect() Rect
    }

    class LineLayout {
        +node : Node
        +parent : BlockLayout
        +previous : Optional~LineLayout~
        +children : List~TextLayout~
        +x : Number
        +y : Number
        +width : Number
        +height : Number
        +layout() None
        +paint() List~DrawCommand~
    }

    class TextLayout {
        +node : Text
        +word : str
        +parent : LineLayout
        +previous : Optional~TextLayout~
        +children : list
        +font : Font
        +x : Number
        +y : Number
        +width : Number
        +height : Number
        +layout() None
        +paint() List~DrawCommand~
    }

    DocumentLayout *-- "1" BlockLayout : children
    BlockLayout *-- "0..*" BlockLayout : children in block mode
    BlockLayout *-- "0..*" LineLayout : children in inline mode
    LineLayout *-- "0..*" TextLayout : children

    BlockLayout --> BlockLayout : previous
    LineLayout --> LineLayout : previous
    TextLayout --> TextLayout : previous

    BlockLayout ..> DrawRect : creates in paint
    TextLayout ..> DrawText : creates in paint
```

### Drawing commands and geometry

```mermaid
classDiagram
    direction TB

    class Rect {
        +left : Number
        +top : Number
        +right : Number
        +bottom : Number
        +contains_point(x : Number, y : Number) bool
    }

    class DrawRect {
        +rect : Rect
        +color : str
        +execute(scroll : Number, canvas : Canvas) None
    }

    class DrawText {
        +rect : Rect
        +left : Number
        +top : Number
        +bottom : Number
        +text : str
        +font : Font
        +color : str
        +execute(scroll : Number, canvas : Canvas) None
    }

    class DrawLine {
        +rect : Rect
        +color : str
        +thickness : Number
        +execute(scroll : Number, canvas : Canvas) None
    }

    class DrawOutline {
        +rect : Rect
        +color : str
        +thickness : Number
        +execute(scroll : Number, canvas : Canvas) None
    }

    DrawRect --> Rect : rect
    DrawText *-- Rect : rect
    DrawLine *-- Rect : rect
    DrawOutline --> Rect : rect

    Chrome ..> DrawRect : creates
    Chrome ..> DrawText : creates
    Chrome ..> DrawLine : creates
    Chrome ..> DrawOutline : creates
```
