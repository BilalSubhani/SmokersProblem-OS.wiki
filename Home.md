# Welcome to the SmokersProblem-OS wiki!

## 1. Problem Statement 🎯

The Cigarette Smoker's Problem involves a dealer and three smokers who require specific combinations of ingredients to smoke. The challenge is to synchronize their interactions using POSIX semaphores to avoid deadlock and ensure efficient resource management.

## 2. Introduction 🚀

This project simulates the Cigarette Smoker's Problem using C programming language and POSIX semaphores. It consists of a dealer (`Dealer.c`) and three smokers (`SmokerA.c`, `SmokerB.c`, `SmokerC.c`). Each smoker waits for a unique combination of ingredients (represented as semaphores) to be placed on the table by the dealer before smoking a cigarette.

## 3. Explanation of the Solution Implemented

The solution leverages POSIX semaphores (`sem_t`) for synchronization:
- **Dealer (`Dealer.c`)**: Randomly selects two ingredients and signals the respective semaphores.
- **Smokers (`SmokerA.c`, `SmokerB.c`, `SmokerC.c`)**: Each smoker waits for their required ingredients using `sem_wait`, then signals the dealer (`SendMore`) after smoking to indicate readiness for the next round.

## 4. Key Concepts ℹ️

- **POSIX Semaphores**: Used for inter-process synchronization.
- **Concurrency**: Managing multiple processes to simulate interaction without race conditions.
- **Randomization**: Generating random events to simulate real-world scenarios.

## 5. Constraints 🚫

- **Deadlock**: Prevented by using `sem_trywait` to avoid blocking operations.
- **Resource Management**: Ensuring proper allocation and release of resources (ingredients).

## 6. Future Changes to Improve 🔧

Future enhancements may include:
- Adding more complex interactions between the dealer and smokers.
- Enhancing logging and error handling for better debugging.
- Optimizing performance and scalability for larger simulations.

Feel free to explore the code and experiment with different scenarios to deepen your understanding of synchronization and concurrency in C programming using POSIX semaphores.
