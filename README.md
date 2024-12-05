# Polar Bear Route Optimizer

Polar Bear Route Optimizer is a C++ application that optimizes delivery routes for restaurants and their riders using Dijkstra's shortest path algorithm.

## Overview
This application takes a grid-based city map and processes multiple test cases containing different restaurants, their riders, and delivery orders. It calculates the most efficient route for riders to deliver food within the specified time limits, minimizing the overall delivery time.

## Features
- Implementation of Dijkstra's Algorithm for shortest path calculation on a 2D grid.
- Nearest-neighbor heuristic to assign the closest order to the rider dynamically.
- Handles multiple test cases sequentially.
- Time limit checking to ensure food is delivered within the acceptable window.
- Visual console "loading" and styled terminal outputs for a better user experience.

## Usage
The application reads input from a text file named `polarbearinput.txt` located in the same directory as the executable.

### Input Format (`polarbearinput.txt`)
The input is structured as follows:
- The first line contains the number of test cases.
- For each test case:
  - `GridSize NumberOfRiders NumberOfRestaurants`
  - For each restaurant:
    - `RestaurantName Location(Node_Index) NumberOfOrders`
    - For each order:
      - `OrderName Location(Node_Index) DeliveryTimeLimit`

### Example
```text
2
5 2 2
BurgerPalace 10 2
Beef 7 5 
Zinger 15 8 
PizzaPlanet 18 1
Tikka 21 5 
5 2 1
CurryHouse 10 3
Chicken 2 7 
ButterChicken 18 5
Biryani 15 2
```

## Compilation & Execution
This project is set up as a Visual Studio C++ project (`.sln`). 
1. Open `Polar_bear.sln` in Visual Studio.
2. Build the solution (Ctrl+Shift+B).
3. Run the project (F5 or Ctrl+F5).
Make sure `polarbearinput.txt` is present in the working directory before running.
