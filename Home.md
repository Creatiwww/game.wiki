![](http://yuml.me/cb0813bb)
yuml code: http://yuml.me/edit/cb0813bb
%2F%2F Game classes diagram 
%2F%2F Class description 
[Main|-worldRender; -worldController; -assetsManager; +paused| +create(); +render(); +resize(); +-pause(); +resume(); +dispose()|game loop]
[WorldController|-sprites; -actorsController; -aiController;  -screenController| +update(float deltaTime); +getSprites(); -init()|game logic and facade for other controllers]
[WorldRender|-worldController; -camera; -batch|+render();+resize();+dispose();-init()|rendering game game world]
%2F%2F Relationships between classes  
[<<ApplicationListener>>]^-.-[Main] 
[GameConstants|||holds general game constants]
 [Main|||main game loop is here]->[AssetsManager|||resources management] 
[Main]->[WorldController]
 [Main]->[WorldRender]
[WorldRender]->[WorldController]
 [WorldController]<->[AssetsManager]
%2F%2FWorld controller facade
[WorldController]<->[AIController||AI logic is here]
[WorldController]->[ActorsController]
 [ActorsController]->[<<ProductPlayableActor>>] 
[ActorsController]->[<<CreatorPlayableActor>>]
 [ActorsController]->[<<ProductAIActor>>] 
[ActorsController]->[<<CreatorAIActor>>] 
[WorldController]->[ ScreenController]
[ ScreenController]->[<<Stage>>]
%2F%2FFactory for units 
[<<ProductAIActor>>]^-.-[AIActor1]
 [<<ProductAIActor>>]^-.-[AIActor2]
 [<<ProductPlayableActor>>]^-.-[PlayableActor1|||Controllable units]
 [<<ProductPlayableActor>>]^-.-[PlayableActor2|||Controllable units]
 [CreatorPlayableActor1]-.->[PlayableActor1]
 [CreatorPlayableActor2]-.->[PlayableActor2] 
[<<CreatorPlayableActor>>]^-.-[CreatorPlayableActor1] 
[<<CreatorPlayableActor>>]^-.-[CreatorPlayableActor2]
 [CreatorAIActor1]-.->[AIActor1] 
[CreatorAIActor2]-.->[AIActor2] 
[<<CreatorAIActor>>]^-.-[CreatorAIActor1]
 [<<CreatorAIActor>>]^-.-[CreatorAIActor2]
 %2F%2F Game screens
 [<<Stage>>]^-.-[GameStage|||Main game screen] 
[<<Stage>>]^-.-[GamePauseStage|||Pause screen] 
[<<Stage>>]^-.-[GameOwerStage|||Game over screen] 
[<<Stage>>]^-.-[GameHelpStage|||Game help screen]
