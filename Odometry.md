To determine the precise location of the spacecraft at arbitrary points in its flight, we developed a system to note the timing of sunrise and sunsets (henceforth "sunwends") and use them to deduce our location at any given time.

## Theory

This process begins by assuming an orbital path near one precomputed in GMAT,
```latex
  \lambda(t) = \Lambda(t)    \label{zeroth-order}
     \phi(t) = \Phi(t)  
        h(t) = H(t)
```

Of course, in reality, it would be foolish to assume that we can predict our orbit precisely. Variations in initial velocity of as little as 1 m/s can put us off by hundreds of kilometers several orbits down the line, and some environmental factors such as drag are impossible to accurately predict. Therefore, it became necessary to update this position based on observations:
```latex
  \lambda(t) = \Lambda(t) + \nabla \lambda (o(t) - O(t))    \label{first-order}
     \phi(t) = \Phi(t) + \nabla \phi (o(t) - O(t))
        h(t) = H(t) + \nabla h (o(t) - O(t))
```
Where o(t) is the observation vector at a given time and O(t) is the expected observation vector based on the precomputed GMAT simulation.

The operators `\nabla \lambda`, `\nabla \phi`, and `\nabla h` are linear when perturbations are small, and thus can be computed via linear regression over a series of perturbed simulations. We ran simulations centered around a single precomputed canonical one, where the initial position varied by about 2&thinsp;m, the initial velocity by about 0.5&thinsp;m/s, and the drag area by about a factor of 3. In each simulation, the measured sunwend times were also artificially granted an uncertainty about 0.25&thinsp;s to simulate imperfect measurement techniques.

Rather than computing the gradients of all three coordinates with respect to every single observation at every point in time, we cut down the number of derivatives to store by approximating the latter terms of the first-order system with splines.
```latex
  \lambda_j(t) = \Lambda(t) + spline(t, \nabla \lambda_j1 (o(t) - O(t)), \nabla \lambda_j2 (o(t) - O(t)), ...)    \label{spline}
     \phi_j(t) = \Phi(t) + spline(t, \nabla \phi_j1 (o(t) - O(t)), \nabla \phi_j2 (o(t) - O(t)), ...)
        h_j(t) = H(t) + spline(t, \nabla h_j1 (o(t) - O(t)), \nabla h_j2 (o(t) - O(t)), ...)
```
where `j` is the index of the upcoming orbit. Each sunset, `j` increments and a new set of spline interpolants in computed with the new observation and the next set of gradients. `\lambda_j1` etc. are the nine reference points during orbit j onto which the actual position was spline-interpolated. Furthermore, the lengths of `o(t)` and `O(t)` are limited to the last nine sunrises and nine sunsets. With this method, the number of derivatives reduced from potentially infinite to the number of orbits (~80) times the number of spline interpolants (9) times the number of recalled observations (18) times the number of coordinates (3), or only about 40&thinsp;000 floating point values.

## Results

With all of that potential variation and uncertainty, the satellite guessed its position less accurately via the spline method than with the zeroth-order method on the first simulated orbit. After that, though, the accuracy gradually increased until the ninth orbit, where a simulated satellite offset from its expected position by 200&thinsp;km could guess its actual position to within 30.

While more simulations and more precise sunwend detection could help to improve that accuracy, the primary limiting factor at this point is the linear method itself. A more advanced method using a neural network or analytic orbital mechanics could achieve much higher accuracy. However, this spline method is sufficiently accurate for our needs.
