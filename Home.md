yuml code: http://yuml.me/edit/a4092567

%2F%2F Game classes diagram
 
%2F%2F Class description 
%2F%2F user classes
[Main| -worldController; -assetsManager; -paused | +create(); +render(); +resize(); +pause(); +resume(); +dispose() | game loop]
[WorldController| -batch; -actualScreen; -actorsController; -aiController;  -screenController | +getActualScreen(); +getActorsController(); +getBatch() | facade for other controllers]
[ActorsController| -creatorPlayableActor1;-creatorPlayableActor2 ...; -myActorsArray | +getActors(); +spawnActor()| spawn and control Units] 
[MyScreen|-batch; -actorsController; -gameStage|+render(); +resize(); +pause(); +resume(); +dispose(); +hide; +show|add actor to stage in loop, call for game stage draw; ]
[GameConstants|+VIEWPORT_WIDTH;+VIEWPORT_HEIGHT||holds general game constants]
[AssetsManager|-worldController||resources management] 
[AIController|-worldController||AI logic is here]
[ScreenController|||]
[PlayableActor1|||Controllable units]
[PlayableActor2|||Controllable units]
[GameStage|||]

%2F%2F framework classes
[SpriteBatch{bg:green}]
[Game{bg:green}]
[Screen{bg:green}]
[StretchViewport{bg:green}]

%2F%2F Relationships between classes  
[Game]^-[Main]
[Main]->[AssetsManager] 
[Main]->[WorldController]
%2F%2FWorld controller facade
[WorldController]<->[AssetsManager]
[WorldController]<->[AIController]
[WorldController]->[ActorsController]
[WorldController]->[GameScreen]
[WorldController]->[SpriteBatch]
[WorldController]->[ScreenController]
[ActorsController]->[<<ProductPlayableActor>>] 
[ActorsController]->[<<CreatorPlayableActor>>]
[ActorsController]->[<<ProductAIActor>>] 
[ActorsController]->[<<CreatorAIActor>>] 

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

%2F%2F Game stages and screens
[Screen]^-[MyScreen]
[MyScreen]->[WorldController]
[MyScreen]->[GameStage]
[MyScreen]->[StretchViewport]
[MyScreen]->[ActorsController]
[GameScreen]-^[MyScreen]
