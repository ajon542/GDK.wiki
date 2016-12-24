* Component Communication
  * One way (not requiring response)
  * Two way (requiring a response)
  * Zero way (no direct communication)

The problem with communication directly between components is they will then depend upon the other component. This other component may have dependencies with another component, and this will make testing of components unwieldy. From a high level, the communication must go through a presenter/controller. For example, a Slot Presenter will contain multiple components such as Reels and HUD. For example, when the reels finish spinning, they notify the Slot Presenter. The Slot Presenter then notifies the HUD to display the win amount. This way, the Reels component will not have to know anything about the HUD component or vice versa. Put another way, the Reels Component should never directly communicate with the HUD component.

We will definitely need to be careful the Slot Presenter doesn't become a dumping ground for everything.

A slot game, by definition, is very closely tied to the Reels Component. Many parts of the game are going to want to listen to different events propagated by the Reels Component.



