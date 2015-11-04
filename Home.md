# fbUI

## Basic architecture

### Input events

The main event loop located in common/uiEvents.bas. Checks [SCREENEVENT](http://www.freebasic.net/wiki/wikka.php?wakka=KeyPgScreenevent) every millisecond. If it gets an event, the information will be put into a `uiEvent` and a new thread of  `uiWindowEventDispatcher(event as uiEvent ptr)' is spawned.

uiWindowEventDispatcher then just grabs the instance of uiWindow and calls `HandleEvent`. The window will then forward the input to the appropriate child control and change the focus if needed.

Input-events will bubble up the tree and potentially change the internal state of a control.

### Draw requests

Every `uiControl` can request to be redrawn onto the screen by calling `uiControl.Redraw()`. If the parent of the control is also a control, the parent will be notified to redraw itself. Otherwise, the window will be notified to draw the element. Redraw() is usually called when an input changed something on the control.

The uiWindow has an internal FIFO buffer in which all requests are parked. In uiWindow.Main(), the window just waits for new entries in the buffer to draw them. This means there is only a single thread that manipulates the output buffer - so we don't have to worry about mutexing or side-effects.

Draw-requests bubble down.

### Synchronization

There is none. What is displayed on the screen does not represent the internal state of the UI 100% correct all of the time. And right now, there is no need to fix that. As long as the logical tree still makes sense, the display will catch up eventually. Fast handling of input events is far more important than keeping the screen fresh. Which is also why `uiWindow.Main()` runs at the refresh rate of the monitor (say, 60 times per second), while the input loop runs 1000 times per second.
