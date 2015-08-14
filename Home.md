yuml code: http://yuml.me/edit/740b4c8e
`
%2F%2F Game classes diagram
 
%2F%2F Class description 
%2F%2F user classes
[Main| -worldController; -assetsManager; -paused | +create(); +render(); +resize(); +pause(); +resume(); +dispose() | game loop]
[WorldController| -batch; -actorsController; -aiController;  -screenController | +getActorsController(); +getBatch(); getScreen() | facade for other controllers]
[ActorsController| -creatorPlayableActor1;-creatorPlayableActor2 ...; -myActorsArray | +getActors(); +spawnActor()| spawn and control Units] 
[MyScreen|-batch;-actorsController;-gameStage|+resize();+pause();+resume();+dispose();+hide();+show()|add actor to stage in loop]
[GameConstants|+VIEWPORT_WIDTH;+VIEWPORT_HEIGHT||holds general game constants]
[AssetsManager|-worldController||resources management] 
[AIController|-worldController||AI logic is here]
[ScreenController|-gameScreen;-WorldController|+getScreen()|]
[PlayableActor1|||Controllable units]
[PlayableActor2|||Controllable units]
[GameStage|||]
[GameScreen|-gameStage|+render();|]

%2F%2F framework classes
[SpriteBatch{bg:green}]
[Game{bg:green}]
[Screen{bg:green}]
[StretchViewport{bg:green}]
[Stage{bg:green}]


%2F%2F Relationships between classes  
[Game]^-[Main]
[Main]->[AssetsManager] 
[Main]->[WorldController]

%2F%2FWorld controller facade
[WorldController]<->[AssetsManager]
[WorldController]<->[AIController]
[WorldController]->[ActorsController]
[WorldController]->[SpriteBatch]
[WorldController]<->[ScreenController]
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
[ScreenController]->[MyScreen]
[MyScreen]-^[StretchViewport]
[MyScreen]->[ActorsController]
[MyScreen]->[WorldController]
[GameScreen]-^[MyScreen]
[GameScreen]->[GameStage]
[GameStage]-^[Stage]
`