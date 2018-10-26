# IThread class  
extends Service<String>  
implements GUIConstants

## Methods
||||
|-|-|-|
|protected Task<String>|createTask()|Overriden method from Service<String>, returns a Task object that reads a string from the server|
|protected void|succeeded()|Overriden method from Service<String>, calls this.restart(), so that it repeats it's task whenever it's done.|