* State machine (base game, features, free spins, reels)
  * Game states
    * StateConfiguration
    * StateIdle
    * StatePlay
    * StatePayWin
    * StateGameOver
  * Slot states
    * StateBeginPlay
    * StateEvaluate
    * StateSpinReels
      * TODO: Figure out a way to skip this state if there isn't anyone doing reel spin processing
    * StateSpinComplete