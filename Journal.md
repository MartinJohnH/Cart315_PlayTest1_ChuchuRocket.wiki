# Journal documenting the development process 

## Playtest #1 evaluation - prototyping the new mechanic

My new mechanics that I added are the addition of a second player and the addition of placing walls. 
 
During the first playtest I got good feedback regarding my new mechanic.
The comments from the playtesters where positive and found the game challenging. There were 3 main concerns brought up during the playtest:

    1. The walls did not get eventually destroyed leading to player's getting stuck.
    2. The spawning location of the walls was confusing 
    3. The timing between new walls spawning was random and it caused confusion 
 
The takeaway from this playtest was that the implementation of my game mechanics created too much confusion. There was too much happening at once. The main problem was that players could not locate themselves quick enough. So I decide to revisit the way of how walls spawn and despawn. 

Most people had to ask me how to play. I did not want to say much, but because I was at a starting phase, I told them the commands and the objective. However, because the connection between how to play and the goal where a bit disconnected or not clear, I sometimes had to explain a bit more. This indicated that I needed to rethink my UI and how to teach people my game in the easiest most comprehensive way.  

Some recommendation that I got where to spawn the walls at a specific location instead of making it random like at the corners or in the middle. I got recommendations regarding to the time it took for a wall to spawn. I also got recommendations to have the wall destroy themselves after an amount of time. It was great to hear these potential solutions, but I had to dig deeper and figure out what where the problems I was facing. Another suggestion was to change the initial wall colour from brown to a more neutral colour like white. This is because the brown was too close in tint to the red wall colour and I think this lead to some further confusion while playing.

Overall I think this was a successful first playtest. Although I have to work on some features and fix some problems, I got the impression that my new mechanics where good ideas. 


## Playtest #2 evaluation - alpha test

During this playtest, I encouraged participants to play my game a few times so that I could get a better overall feedback as I was testing for balance, difficulty and coherence. There were 3 major changes that I made to the game for the 2nd playtest: 

    1. I made the wall spawn always the same location near the middle of the game board.
    2. I added a decay to the walls so that after 20 hits, they would break
    3. I enhanced the overall design of my game

When the participants where playtesting my game, I realized that they where less confused because they could expect that where there wall was going to spawn. They told be that they spent less time searching/scanning the board to find their wall and more time playing and enjoying the game. The new problem related to the spawning of the walls was that players had difficulty getting their walls at their desired locations before their the other player pressed the spacebar. Now I know that placing your walls in a strategic location before your opponent is one of the goals. However, this was creating too much of a race condition of who could press the keys the fastest. I knew I had to revisit the spawning of the walls yet again.  

Players liked the addition of wall breaking after a certain amount of hits. They did not get stuck and made the game progress better. However they did not like that there was no visual queue to show that they were breaking when a train hit them. This meant there was another problem with the walls. The lack of visual decay was increasing the player's confusion. The players would see the walls disappear and they would not know what caused it. Some suggested cracking or sounds to indicate the decay. 

Another modification I did was to change the direction for one of the trains when they hit a wall. Previously, when a blue or red train hit a wall, it would turn right. This lead to the trains overlapping and made it difficult for player to differentiate the difference between which player was which. To solve this problem, I decide to make one of the trains turn in the opposite direction. This made the game better as the two players could distinguish themselves from one another.  

I enhanced the design of my game to help players understand a bit more how my game works. I made 3 major design changes as well as improving the aesthetic.

    1. I replaced the blue and red blocks with small model trains
    2. I replaced the grey cylinders with a four way entrance/arch 
    3. I added a instruction page in the beginning, indication the controls

By making these 3 design additions, it facilitated the learning curve of my game because the controls themselves can be confusing and can be difficult for a beginner to grasp. By changing the simple geometric shapes into simple models, it made it easier to instinctively know what they need to do. I didn’t need to explain at all how the game worked even for the player that did not previously playtest my game. The feedback I got was positive and encouraging. The addition of the instruction page that gets displayed as soon as you hit play helped the players learn the control with ease. 

This was a great playtest. I good feedback and it seemed like the players where having fun. 
  

## Playtest #3 evaluation - beta test

This playtest was to test the quality and polish of the game. Since the previous playtest, I fixed some errors and bugs, finished the design by adding some animations and worked on the overall polish. I find because of time and how close this playtest was compared to the other one, I did not get time to add the progressive decay nor sounds. This was a good playtes. People enjoy my game and had fun playing it. They were laughing and wanting to play again to beat their opponent. I was happy with how the game evolved and got to this point. 

One of the important things that I fixed was the spawning of the walls. I had finally found a solution. Once you place a wall, the next wall will spawn to the right on the adjacent tile. This was a great solution because when I asked about at then end of the playtest, the participants did not even notice it. That is when I knew I had a solution for that problem.  

Since the 3rd playtest, I added sounds and a progressive decay to the wall and asked some friends to test it out. They enjoyed it and like the adition. I also asked some friends who are not taking this class to test the game and I got very positive feedback. 


## Reflection on the final game

I am very happy the end result of my game. I enjoyed the process, but I found it a bit long as I am used to game jam :) I like the iterative approach to game making as it made the end result far superior than the initial playtest. I also like the minimalist design as I find it balances well with the complexity of the game mechanics. However, I must say that after playing this game for the entire semester, I got a bit board playing it, but it put a smile on my face when I saw others laughing and having fun playing my game. That is when I declared my game a success. Sometimes we (game developers) get so caught up in the small details while developing a game that we forget the number one most import thing, the player having fun. These playtests allowed me to re-evaluate the direction of my game and helped me adjust it and improve it. This was a fun project!