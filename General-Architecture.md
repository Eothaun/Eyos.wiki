We have decided to keep the general architecture of the game as small as possible and as modular as possible. Therefore we split the game into multiple parts. The main parts are `Eyos` and the `Engine` layer. Eyos will function as the client mainly. This means that it will be constructed out of all components which are necessary for displaying the game and interact with it: the render, input, event management as well as all gameplay systems. The `Engine` project will contain all generic blueprint classes and low-level functionalities: e.g. the network layer, esc.

**Our Architecture in an overview:**

![](https://lh5.googleusercontent.com/q7YgVzO3RJ5x2L_uGIrzMuYLmaite1bKCJw_Fugjr3sD01y7y-FTFXCzcju5H_pE_NUCx-NL3Y4LJ0K9C8q4=w1365-h888)