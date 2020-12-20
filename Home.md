* 1. > 
***
Welcome to the ex2 wiki!

Authors:


 Natali Djavarov 
Liron Asaraf

***********
How To Play The Game:
in order to play the game you need to go into the project file location inside the termianl/cmd and write in the next format:
 java -jar Ex2.jar "id" "scenario" and the desired scenario will run with the desired id registered else wise you can run the Ex2 class inside the src/gameClient package and you will need to sign in with your id and desired scenario , have fun playing the game 👍 
***********
How to play the game methods:
moveAgants- we want to make the agents move foreword to the closet pokemon he will find, this function helps us "tell" the agent to move by collecting them first, and "tell" them to which edge go.

findEdge – to make the game more useful and get the highest grade we need first to find where are the pokemons on the graph, this function helps us to find the pokemons in the game by using HashSet, we search on the graph and save all the pokemons we found.

nextNode- this function helps us to find the shortest path to the next pokemons, then the agent can go to the closet pokemon that he finds.
We collect all the "GeoLocation" we found to every pokemon and then we search the shortest path to that point.

Jsontograph- in this function we take all the details we need for the game, the graph we play, agent ID, and where we want to put our agent.

Init – we init the game every time the game stops, he init the graph, the pokemons, and the agent every time.




and our grade scores are 🥇 
stage      	  grade	            moves            id

***

0	            147	             281               	206955841

***

1	             519	    541	                206955841

***

2	             292	    270               	206955841
 
***

3	             726	    541	                 206955841

***

4	             146	     271	         206955841

***

5	              539       	540      	206955841

***

6	              79              	271	        206955841

***

7	              337	        541        	206955841

***

8	               73	        272      	206955841

***

9	              570         	540      	206955841

***

10	              195	        271	       206955841

***

11	              1477	         542         	206955841

***

12	              52	         272       	206955841

***

13	              194         	543	       206955841

***

14	               110	        271	        206955841

***

15	              144	        543	        206955841

***

16	              259	         273    	206955841

***

17	              719	         545	       206955841

***

18	              40	         272	       206955841

***

19	             240	         545	      206955841

***

20	             159	         273      	206955841

***

21	             110	         545       	206955841

***

22	             173	         273      	206955841

***

23	              193	          545        	206955841
 
***********

