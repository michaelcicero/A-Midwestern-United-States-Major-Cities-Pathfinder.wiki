Welcome to the A-Midwestern-United-States-Major-Cities-Pathfinder wiki!

A* Midwestern United States Major Cities Pathfinder

Objective

This program will implement A* search on a map of major cities in the United States Midwest.

Implementation Details

MidwestCities.txt is stored in dictionary “d”. MidwestCitiesDistance.txt is stored in dictionary “d2”. The function “cost” will read in a start city and an end city. Cost will find the Euclidean distance of the cities coordinates and add the distance by road to the Euclidian distance; the result will be returned as the heuristic. Function “AStar” will use a priority queue “frontier” ordered by cost from the cost function to locate optimal routes.
Running the program
The program will be run with the following input to a terminal. The input below is to be entered to the directory containing the python file and two text documents. The input listed below is for python 3.
“py final_project.py MidwestCities.txt MidwestCitiesDistance.txt”
This program prompts the user to input two cities. One city is the start point and one city is the destination. The program will output the best path from the start point to the destination. It will do so by reading in two text documents (arguments listed above). One document will contain distance by road from each city to all its neighboring cities. The other document will contain city coordinates. 


