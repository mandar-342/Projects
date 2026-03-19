# QuantRoute – Quantum Supply Chain Optimizer

Repo Link: [Click Here!](https://github.com/mandar-342/Capstone-Project)

---

I started this project with a pretty straightforward question - how do logistics companies figure out the cheapest route between a bunch of cities? Turns out that question gets impossibly hard for classical computers the moment you scale up, because the number of possible routes grows as (n-1)! which just explodes. That's the Travelling Salesman Problem, and it's been unsolved efficiently since the 1930s. I wanted to see if QAOA (Quantum Approximate Optimization Algorithm) could handle it. I picked 4 Indian cities - Delhi, Mumbai, Chennai, and Kolkata - with a real shipping cost matrix, and built a full quantum pipeline in Qiskit to find the cheapest route. The hardest part by far was the QUBO formulation - you can't just hand a quantum circuit a routing problem, you have to translate every constraint (each city visited exactly once, each position filled exactly once) into penalty terms baked into the objective function. Getting the penalty coefficient right took a lot of experimentation. To make sure the result was actually correct, I ran the same problem through classical brute force and a NumPy eigensolver alongside QAOA - all three came back with the same route, which was the moment I knew the implementation was working. I also put together a scaling analysis showing that while quantum is slower for 4 cities, the crossover happens around 10 cities and the advantage just compounds from there.

Tech: `Python` `Qiskit 0.45.3` `Qiskit-Aer` `Qiskit-Optimization` `Qiskit-Algorithms` `NumPy` `Matplotlib` `Google Colab`

Contributors: `Mandar Bhalerao`

Papers Referenced:
* E. Farhi, J. Goldstone & S. Gutmann, A Quantum Approximate Optimization Algorithm, 2014
* A. Lucas, Ising Formulations of Many NP Problems, Frontiers in Physics, 2014
* J. Preskill, Quantum Computing in the NISQ Era and Beyond, Quantum, 2018
