The ui.MainApplication is our main class which starts the UI
- It uses an fxmlLoader to build the bottom Pane from the ui.IcarusMain.fxml
- The ui.IcarusMain.fxml uses the ui.IcarusMainController.java as controller
- It also creates an instance of di.Context which is our IOC container (handles @Inject and @PostConstruct)
- All basic components should be put into the context here (for example an implementation of an IIcarusSession)
- The IcarusMainController is also wired with the context here# 