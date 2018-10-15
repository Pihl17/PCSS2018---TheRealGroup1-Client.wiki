public class GUI extends [Application](https://docs.oracle.com/javase/8/javafx/api/javafx/application/Application.html) implements [GUIConstants](GUIConstants)

Found in package Client.GUI

(Short description of class)

#### Variables:
JFXPanel jfxPanel

[GridPane](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/layout/GridPane.html) gridPane

[GridPane](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/layout/GridPane.html) mainPane

[GridPane](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/layout/GridPane.html) chatPane

Scene mainScene

VBox chatlog

TextField chatField

Button sendButton

[Player](Player) player

[ArrayList<Player>](https://docs.oracle.com/javase/8/docs/api/java/util/ArrayList.html) others


#### Methods:
public void start(Stage stage) throws Exception:  
Overriden method from Application class. Sets up the mainScene variable and adds it to the stage before calling it's show method. An object of the [IThread](IThread) class' then started.

public [GridPane](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/layout/GridPane.html) ChatPane():  


public void SetUpChatlog()

public TextField ChatField()

public Button StartButton()

public Button SendButton()

public void SendToChat(TextField field)

public void AddToChat([Label](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/control/Label.html)... labels)

public void SetChat([Label](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/control/Label.html)... labels)

public [GridPane](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/layout/GridPane.html) CreateGrid()

public void movePlayer(String output)