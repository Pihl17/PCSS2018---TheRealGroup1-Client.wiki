public class GUI  
extends [Application](https://docs.oracle.com/javase/8/javafx/api/javafx/application/Application.html)  
implements [GUIConstants](GUIConstants)  
Found in package Client.GUI

Class used to set up, display and update the GUI window.

#### Variables:
[JFXPanel](https://docs.oracle.com/javase/8/javafx/api/javafx/embed/swing/JFXPanel.html) jfxPanel

[GridPane](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/layout/GridPane.html) gridPane

[GridPane](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/layout/GridPane.html) mainPane

[GridPane](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/layout/GridPane.html) chatPane

[Scene](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/Scene.html) mainScene

[VBox](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/layout/VBox.html) chatlog

[TextField](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/control/TextField.html) chatField

[Button](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/control/Button.html) sendButton

[Player](Player) player

[ArrayList<Player>](https://docs.oracle.com/javase/8/docs/api/java/util/ArrayList.html) others


#### Methods:
public void start([Stage](https://docs.oracle.com/javase/8/javafx/api/javafx/stage/Stage.html) stage) throws Exception  
Overriden method from Application class. Sets up the mainScene variable and adds it to the stage before calling it's show method. An object of the [IThread](IThread) class' then started.

public [GridPane](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/layout/GridPane.html) ChatPane()  
Sets up the pane for the chatlog, chatField and sendButton, returning it as a GridPane.

public void SetUpChatlog()  
Adds empty Labels into the chat based on the CHAT_MAX_LOGS constant found in [GUIConstants](GUIConstants).

public [TextField](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/control/TextField.html) ChatField()  
Sets up and returns the chatField variable.

public [Button](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/control/Button.html) StartButton()  
Sets up and returns the button for starting a game.

public [Button](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/control/Button.html) SendButton()  
Sets up and returns the button for sending chat messages.

public void SendToChat([TextField](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/control/TextField.html) field)  
Sends what is written in the TextField argument as a String to the server, unless it's empty or starts with "/avatar ".

public void AddToChat([Label](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/control/Label.html)... labels)  
Adds the labels to the chat, while removing old logs.

public void SetChat([Label](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/control/Label.html)... labels)  
Calls the chatlog.getChildren().setAll() with labels as the argument.

public [GridPane](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/layout/GridPane.html) CreateGrid()  
Sets up and returns the gridPane. This method also sets up the event filter that awaits and reacts on mouse clicks.

public void movePlayer(String output)  
Changes or adds an avatar based on the position.  
Awaits a String of the structure "id x y a", with id being the user's id, x and y being the coordinates, and a being an int that represents the avatar.  
If no player with the id exists, then will a new one be constructed with it.
