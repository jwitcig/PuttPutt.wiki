
## ViewControllers
### MessagesViewController
MessagesViewController handles all things iMessage. It sends & receives messages, interprets them, and when appropriate, launches the GameViewController

### GameViewController
GameViewController sets up the SceneKit scene, adds all gesture recognizers, and other UI elements. GameViewController holds a reference to a Putt game object to update the UI based on the game events. GameViewController is responsible to assembling the game session data from the scene and game into a PuttMessageWriter. This writer is used to generate a MSMessage that is passed back to MessagesViewController to be sent.