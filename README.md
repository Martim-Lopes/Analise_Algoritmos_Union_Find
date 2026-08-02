# Union-Find Algorithms Analysis

Java implementation and analysis of the **Union-Find (Disjoint Set)** data structure, with a focus on time complexity and performance.

## Purpose

The goal of this project is to understand different implementations of Union-Find and compare their theoretical and empirical performance.

## Features

- Multiple implementations:
  - Quick-Find
  - Quick-Union
  - Weighted Quick-Union (and path compression, if implemented)
- Core operations:
  - `union(p, q)` – joins two sets
  - `connected(p, q)` – checks whether two elements belong to the same set
- Simple test cases to compare the number of operations and execution time across implementations

## Technologies

- Language: Java
- Tools: IntelliJ IDEA (or any Java IDE), Git, GitHub

## How to Run

1. Make sure you have **Java 17** (or a compatible version) installed.
2. Clone the repository:
   ```bash
   git clone https://github.com/Martim-Lopes/Analise_Algoritmos_Union_Find.git
   cd Analise_Algoritmos_Union_Find
   ```
3. Open the project in your IDE or compile via terminal:
   ```bash
   javac src/...  # adjust to your package/structure
   java ...       # main class
   ```
4. Run the `main` class or the provided tests to compare the different implementations.

## What I Learned

- How Union-Find works internally and when it should be used
- How optimizations (weighting, path compression) affect time complexity
- Practical experience with Java, Git and structuring algorithm projects
