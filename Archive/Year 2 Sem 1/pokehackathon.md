
Create a pokemon bot and fight in gen 6 ou


Evaluation of the game state.
Variables would include:
The two active pokemons
Their stat changes
Their status. burn and para should change their stats
the health of all pokemons 
side conditions
hazards
weather

One solution.
Pick a move that should give u a good expected value. ie: if he stay it deals good damage. if he switches out it also does decent damage. 
It would need to factor whether if the opposing pokemon can deal way more damage. So figuring out wether risking it is a good trade. 

The evaluation should know whether clicking swords dance/d dance leads you to a good game state. Maybe u can calculate whether u can kill a mon in the next turn, and they wont have good switch ins.

The evaluation should also know that clicking hazard is a good thing. 

clicking protect is also good if u have leftys or they are toxiced, but they cant be allowed to click a setup move.

how do u figure out the best move of a stall mon? 
I guess it should be discouraged to switch out when it is able to take on hits

Perhaps for each enemy pokemon it should have a maxheap of who has the best matchup at all times. It should change depending on our current pokemons health, their enemies health, and whether if they or me can KO them back. 

I think first implementation is a hyper offense team.
What it should try to do is click a setup move. 
