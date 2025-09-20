# 🎯 Interactive k-Nearest Neighbors (k-NN) Visualization

This project is a real-time, interactive visualization of the k-Nearest Neighbors (k-NN) search algorithm. It was built from scratch using the C programming language and the GLFW library for windowing and graphics.

The application generates a cloud of moving data points. When the user clicks anywhere on the screen, the algorithm instantly identifies and highlights the 'k' points closest to the cursor.

## 🎥 Demonstration 

The green crosses are the nearest neighbors found after a click. The circle's radius is determined by the distance to the k-th neighbor.

<img width="493" height="512" alt="image" src="https://github.com/user-attachments/assets/1e52634f-bc5c-439a-99d9-bab8aa2a3a06" />

---

### ✨ Features

*   **Random Data Generation:** Spawns 100 data points at random positions with random movement vectors.
*   **Interactive Querying:** Finds the k-NN for any point on the screen with a simple mouse click.
*   **Real-time Visualization:**
    *   Highlights the `k` nearest neighbors in green.
    *   Draws lines connecting the query point to its neighbors.
    *   Draws a circle around the query point with a radius equal to the distance of the furthest neighbor (`k`-th neighbor).
*   **Dynamic Points:** The data points are constantly moving, forcing the algorithm to perform a new search at each frame.

---

### 🛠️ Technologies & Tools Used

This project was built using:
<div>
  <img src="https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black" alt="C"/>
  <img src="https://img.shields.io/badge/GLFW-Graphics_Library-557DB5?style=for-the-badge" alt="GLFW"/>
  <img src="https://img.shields.io/badge/OpenGL-Renderer-5586A4?style=for-the-badge&logo=opengl" alt="OpenGL"/>
</div>

*   **C** as the core programming language.
*   **GLFW** for creating the window, context, and handling user input (mouse clicks).
*   **OpenGL (Legacy)** for rendering the 2D graphics (points, lines, circle).

---

### 🚀 How to Build and Run

**1. Prerequisites**
*   A C compiler (like GCC/MinGW).
*   The GLFW library must be downloaded and placed in a known directory.

**2. Update the Compile Command**
You may need to update the include (`-I`) and library (`-L`) paths in the command below to match the location of your GLFW installation.

**3. Compile**
Open a terminal in the project's root directory and run the following command:
```bash
gcc -I "C:\path\to\your\glfw\include" -Wall main.c -o knn_visualizer.exe -L "C:\path\to\your\glfw\lib" -lglfw3 -lgdi32 -lopengl32
