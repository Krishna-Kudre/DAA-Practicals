**Practical 1. Implementation and Time Analysis of Sorting Algorithms**

**Summary:**
The sorting algorithms (Bubble, Selection, Insertion, Merge, and Quick Sort) were implemented and tested. Their execution times were compared to understand their efficiency for different input sizes.

**Conclusion:**
Merge Sort and Quick Sort are faster and more efficient for large datasets, while Bubble, Selection, and Insertion Sort are simple and suitable for small datasets or learning purposes.

**Practical 2. Implementation and Time Analysis of Linear and Binary Search Algorithms**

**Summary:**
Linear Search and Binary Search were implemented and their execution times were analyzed. Linear Search checks elements one by one, while Binary Search works on sorted data by repeatedly dividing the search range.

**Conclusion:**
Binary Search is much faster than Linear Search for sorted data. Linear Search is easy to use but slower for large datasets.


**Practical 3. Implementation and Time Analysis of Max Heap Sorting Algorithm**

**Summary:**
Max Heap Sort is a comparison-based sorting algorithm that uses a Max Heap data structure. It first builds a max heap from the input array and then repeatedly swaps the largest element (root) with the last element, reducing the heap size each time until the array is completely sorted. It has a time complexity of O(n log n) in the best, average, and worst cases.

**Conclusion:**
Heap Sort is an efficient and reliable sorting algorithm with a guaranteed O(n log n) time complexity. It sorts the array in place without requiring extra memory, making it suitable for large datasets. Although it is generally slower than Quick Sort in practice, its consistent performance makes it a good choice when predictable execution time is important.


**Practical 4. Implementation and Time analysis of factorial program using iterative and recursive method**

**Summary:**
The factorial of a number is the product of all positive integers from 1 to that number. It can be calculated using iteration with a loop or recursion where a function calls itself.

**Conclusion:**
Both methods correctly calculate factorials. Iteration is simple and uses less memory, while recursion provides a clear and natural approach for understanding recursive functions.


**Practical 5. Implementation of a knapsack problem using dynamic programming.** 

**Summary:**
The Knapsack Problem finds the maximum value of items that can be placed in a bag with a limited capacity. Dynamic Programming stores previously calculated results in a table, which avoids repeated calculations.

**Conclusion:**
The 0/1 Knapsack problem was successfully implemented using Dynamic Programming. The algorithm gives the maximum possible value within the given capacity and is more efficient than checking every possible combination.

**Practical 6. Implementation of chain matrix multiplication using dynamic programming.**

**Summary:**
Chain Matrix Multiplication is used to find the best order for multiplying a chain of matrices. Dynamic Programming stores the results of smaller matrix chains and uses them to find the minimum multiplication cost.

**Conclusion:**
The Chain Matrix Multiplication problem was successfully implemented using Dynamic Programming. It finds the multiplication order that requires the minimum number of scalar multiplications, making the matrix multiplication more efficient.

**Practical 7. Implementation of making a change problem using dynamic programming.**

**Summary:**
The Coin Change problem finds the minimum number of coins needed to make a given amount. The program uses Dynamic Programming to calculate the minimum coins efficiently.

**Conclusion:**
The Dynamic Programming approach solves the Coin Change problem efficiently by storing previously calculated results. It avoids repeated calculations and gives the minimum number of coins required.

**Practical 8. Implementation of Graph and Searching (DFS and BFS).**

**Summary:**
BFS: Visits nodes level by level and uses a queue.DFS: Goes as deep as possible before backtracking and uses recursion/stack.Both algorithms are used for graph traversal and searching.

**Conclusion:**
BFS and DFS are important graph traversal algorithms. BFS is useful for level-wise traversal and shortest paths in unweighted graphs, while DFS is useful for exploring paths and solving problems involving backtracking.

**Practical 9. Implement prim’s algorithm.**

**Summary:**
Prim’s algorithm repeatedly adds the cheapest edge that connects a selected vertex to an unselected one.

**Conclusion:** 
The program finds a minimum spanning tree and prints its total cost.

**Practical 10. Implement Kruskal’s algorithm.**

**Summary:** 
Kruskal’s algorithm chooses edges from the lowest weight upward, skipping any edge that would create a cycle.

**Conclusion:** 
The program builds a minimum spanning tree with the smallest possible total edge weight.

**Practical 11. Write a program for Floyd-Warshal algorithm**

**Summary:** 
Floyd–Warshall checks whether going through an intermediate vertex gives a shorter path.

**Conclusion:** 
The program finds the shortest paths between all pairs of vertices.

**Practical 12. Write a program for travelling salesman problem**

**Summary:** 
The program tries every possible round trip and compares their total distances.

**Conclusion:**
It finds the shortest tour for the example graph. This method is best for a small number of cities because the number of tours grows quickly.
