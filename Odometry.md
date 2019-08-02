To determine the precise location of the spacecraft at arbitrary points in its flight, we developed a system to note the timing of sunrise and sunsets (henceforth "sunwends") and use them to deduce our location at any given time.

This process begins by assuming an orbital path near one precomputed in GMAT,
```latex
  \lambda(t) = \Lambda(t)  
     \phi(t) = \Phi(t)  
        h(t) = H(t)
```

Of course, in reality, it would be foolish to assume that we can predict our orbit precisely. Variations in initial velocity of as little as 1 m/s can put us off by hundreds of kilometers several orbits down the line, and some environmental factors such as drag are impossible to accurately predict. Therefore, it became necessary to update this position based on observations:
```latex
  \lambda(t) = \Lambda(t) + \nabla \lambda (o(t) - O(t))
     \phi(t) = \Phi(t) + \nabla \phi (o(t) - O(t))
        h(t) = H(t) + \nabla h (o(t) - O(t))
```
Where o(t) is the observation vector at a given time and O(t) is the expected observation vector based on the precomputed GMAT simulation.
