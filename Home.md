![Pokemon_icon](https://user-images.githubusercontent.com/79272744/148688292-072e42a1-86b1-471b-a2f9-1a20844f9e48.png)

## Welcome to our wiki python project on Ex4. In this project We built the Pokemon game.
In this wiki page, we will elaborate on the algorithms that work on the graph, and also illustrate the game resizable GUI with **pygame**

Authors:
>Nadav Moyal
>
>Yehonatan Barel

In order to find the ideal situation for each agent in the game to find the appropriate Pokemon to which we will send it, We first had to find out on which edge of the graph is each agent and each Pokemon and since it is a directed graph we also checked on which side it is based on its type. Then we used the **Dijkstra algorithm** to find the **shortest path**.
We run on all the pokemons and for each one we check if there was a free agent we could send him to the pokemon. If such an agent does exist, we have activated the **Dijkstra algorithm** so we could find the agent the **shortest path** in order to reach the Pokemon.
More Details about the algorithm you can find [Dijkstra's algorithm](https://en.wikipedia.org/wiki/Dijkstra's_algorithm).

We also did a resizable GUI visualization with pygame so we could see in real time the movemet of the agent towards the Pokemon according to the algorithm we built. We also add an exit button so you can exit the game gracefuly,and we also add three additional screens where you can see the level of the given game, the countdown to the end of the game and also the grade that increases during the game, all in real time.
 



## outputs:
## Visualization of the graph:
![show_resizable](https://user-images.githubusercontent.com/79272744/148693960-ae414fe3-cbf5-4358-a849-9026f513087a.gif)

![level_zero](https://user-images.githubusercontent.com/79272744/148693992-58948b5e-7f5d-46b3-8e5a-69e02574b2dd.gif)

## results:
![results](https://i.ibb.co/9qTLgcY/score.jpg)

