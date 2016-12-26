* Object pool (symbol pool)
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
* Scene management
* Skinning system
* Configuration
* Components
  * Slot Component
  * Feature Component
  * Reels Component
  * HUD Component
* Model / Data
* Math and Evaluation
* Unit Tests
* Performance Profiling
* Demo menu (probably dialogs in general)