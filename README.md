**I write fast numerical code for physics problems: C++ on GPUs and clusters, Python for the data analysis.**

Physics MSc student in Italy, focused on data science and high-performance computing. For my bachelor's thesis I worked on quantum many-body simulations of nuclear matter, in a private C++/Fortran/Python codebase running on a SLURM cluster.

**Open to internships for summer 2027** in scientific computing, HPC and data science → [mattia.ballico@gmail.com](mailto:mattia.ballico@gmail.com)

## Selected work

<a href="https://github.com/Mattia04/ALotOfPendulums2"><img src="assets/pendulum.png" width="100%" alt="Double-pendulum fractal: each pixel is a starting angle pair, coloured by how long the pendulum takes to flip"></a>

**[Double-pendulum fractal on the GPU](https://github.com/Mattia04/ALotOfPendulums2)** · C++, OpenCL, HDF5<br>
158 million chaotic trajectories integrated in 15 minutes, about 130× faster than my own CPU version.

<a href="https://github.com/Mattia04/LSN/tree/main/Exercises/Exercises_10"><img src="assets/tsp.png" width="100%" alt="Best tour through 110 Italian cities, and tour length per generation: independent runs versus runs that exchange routes"></a>

**[Parallel genetic algorithm for the travelling salesman](https://github.com/Mattia04/LSN/tree/main/Exercises/Exercises_10)** · C++, MPI · [docs](https://mattia04.github.io/LSN/index.html)<br>
Looks for the shortest tour of 110 Italian cities. Once the 7 MPI processes exchange their best routes, they all reach the same tour, 2% shorter than the best one found without exchange.

<a href="https://github.com/Mattia04/SDeA/tree/main/ex_binary_search_trees"><img src="assets/avl.png" width="100%" alt="Benchmark: nanoseconds per insert, search and remove against the number of keys, up to 268 million"></a>

**[Self-balancing search tree](https://github.com/Mattia04/SDeA/tree/main/ex_binary_search_trees)** · C++20, CMake<br>
Header-only AVL map built on concepts and ranges, benchmarked up to 268 million keys.

## Tools I work with

<table>
  <tr><th align="left">Languages</th><td>C++, Python</td></tr>
  <tr><th align="left">Parallel and HPC</th><td>MPI, OpenMP, OpenCL, SLURM</td></tr>
  <tr><th align="left">Data and ML</th><td>NumPy, SciPy, pandas, matplotlib, seaborn, scikit-learn, TensorFlow/Keras</td></tr>
  <tr><th align="left">Engineering</th><td>CMake, uv, Git, doctest, pytest, Doxygen, LaTeX</td></tr>
</table>
