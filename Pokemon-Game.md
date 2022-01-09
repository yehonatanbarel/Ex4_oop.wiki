Welcome to our wiki python project on Ex4.In this project We built the Pokemon game.
In this wiki page, we will elaborate on the algorithms that work on the graph, and also illustrate the game resizable GUI with **pygame**

Authors:
>Nadav Moyal
>
>Yehonatan Barel

## In order to find the ideal situation for each agent in the game to find the appropriate Pokemon to which we will send it, We first had to find out on which edge of the graph is each agent and each Pokemon and since it is a directed graph we also checked on which side it is based on its type. Then we used the **Dijkstra algorithm** to find the **shortest path**.
#### We run on all the pokemons and for each one we check if there was a free agent we could send him to the pokemon. If such an agent does exist, we have activated the **Dijkstra algorithm** so we could find the agent the **shortest path** in order to reach the Pokemon.
#### Details of the algorithms that operate on the weighted directed graphs.

>##### `shortest_path()`: Returns the shortest path from node id1 to node id2 using [Dijkstra's algorithm](https://en.wikipedia.org/wiki/Dijkstra's_algorithm) .
>##### 
 



## outputs:
## Visualization of the graph:
| A1 | 
|:---------:|
|![A1](https://user-images.githubusercontent.com/79272744/147393215-5ea779af-e80b-4d52-ba75-bf679b49b0c3.png)|
| A2 | 
![A2](https://user-images.githubusercontent.com/79272744/147393213-8c57b7e4-214f-4919-8ab9-b6605d4a14e5.png)|
| check2 | 
![check2](https://user-images.githubusercontent.com/79272744/147393275-5adb067d-66ae-463b-a80e-c43ef9d335c2.png)|

## Run Time:
#### Computer specifications:
(It is recommended to zoom in)
Operating System - Windows 10\
Computer processor - Intel(R) Core(TM) i5-1035G1 CPU @ 1.00GHz   1.19 GHz\
RAM - 20.0 GB
| 1000V, 9000E | 10000V, 90000E | 100000V, 2000000E |  
|:---------:|:---------:|:---------:| 
|![1_000](https://user-images.githubusercontent.com/79272744/147395246-b4c37d2a-7737-4db6-a6d3-ea573094ec38.png)| ![10_000](https://user-images.githubusercontent.com/79272744/147395250-b8d1fd52-4cee-4c49-9f89-97bdff483134.png)| ![100_000](https://user-images.githubusercontent.com/79272744/147395252-166fb6be-bbb6-4f85-a398-be461cccdbfc.png)|

## Diagram of the project: 
| Node | GraphInterface | GraphAlgoInterface |  
|:---------:|:---------:|:---------:| 
| ![Node](https://user-images.githubusercontent.com/79272744/147393118-d5cd11db-c9a1-4ad9-a087-90c87bea0994.png)| ![GrapgInterface](https://user-images.githubusercontent.com/79272744/147393123-e0e9fe75-4b39-4d93-b36b-30e42862d03b.png)|![GraphAlgoInterface](https://user-images.githubusercontent.com/79272744/147393124-2df8a214-35c3-4c3d-9fb0-a71906e09685.png)|



