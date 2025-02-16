# Mathematical model for $C_p$
To map a digital twin with calculations and simulations, a model function with an optimal fit could be created using the available historical data.

# Prerequisites
## historical data
| Windgeschwindigkeit v | Cp    | Leistung in KW |
| --------------------- | ----- | -------------- |
| 3                     | 0.180 | 7.43           |
| 3.5                   | 0.280 | 17.11          |
| 4                     | 0.340 | 30.89          |
| 4.5                   | 0.360 | 46.37          |
| 5                     | 0.380 | 67.45          |
| 5.5                   | 0.400 | 92.89          |
| 6                     | 0.410 | 125.45         |
| 6.5                   | 0.430 | 167.93         |
| 7                     | 0.450 | 218.38         |
| 7.5                   | 0.460 | 274.12         |
| 8                     | 0.460 | 330.33         |
| 8.5                   | 0.460 | 396.38         |
| 9                     | 0.460 | 466.98         |
| 9.5                   | 0.440 | 532.19         |
| 10                    | 0.430 | 600.50         |
| 10.5                  | 0.410 | 670.17         |
| 11                    | 0.400 | 740.92         |
| 11.5                  | 0.380 | 801.95         |
| 12                    | 0.350 | 852.17         |
| 12.5                  | 0.330 | 898.39         |
| 13                    | 0.300 | 934.33         |
| 13.5                  | 0.280 | 953.19         |
| 14                    | 0.250 | 967.00         |
| 14.5                  | 0.230 | 980.89         |
| 15                    | 0.210 | 985.82         |
| 15.5                  | 0.190 | 998.34         |
| 16                    | 0.180 | 1002.32        |
| 16.5                  | 0.160 | 1004.43        |
| 17                    | 0.150 | 1002.45        |
| 17.5                  | 0.140 | 1001.50        |
| 18                    | 0.120 | 1004.01        |
| 18.5                  | 0.110 | 1003.64        |
| 19                    | 0.110 | 1003.67        |
| 19.5                  | 0.100 | 1001.53        |
| 20                    | 0.090 | 1004.30        |
| 20.5                  | 0.080 | 1003.32        |
| 21                    | 0.080 | 1005.58        |

![Leistungskurve__AN_Bonus_1000_54](https://github.com/user-attachments/assets/022e0d14-f968-4430-b9b8-b5d1db6edc8a)

## Model function
Based on the historical data, the course could be described with a 4th degree polynomial function. 

f(x; $k_{0}$, $k_{1}$, $k_{2}$, $k_{3}$, $k_{4}$) = $k_{0}$ $\cdot$ $x^4$ + $k_{1}$ $\cdot$ $x^3$ + $k_{2}$ $\cdot$ $x^2$ + $k_{3}$ $\cdot$ x + $k_{4}$

## Linear adjustment calculation
f(x; $k_{0}$, $k_{1}$, $k_{2}$, $k_{3}$, $k_{4}$) = $k_{0}$ $\cdot$ $x^4$ + $k_{1}$ $\cdot$ $x^3$ + $k_{2}$ $\cdot$ $x^2$ + $k_{3}$ $\cdot$ x + $k_{4}$ mit $k_{0}$ = $\phi_{0}$, $k_{1}$ = $\phi_{1}$, $k_{2}$ = $\phi_{2}$, $k_{3}$ = $\phi_{3}$ and $k_{4}$ = $\phi_{4}$.

$\phi_{0} = x^4, \phi_{1} = x^3, \phi_{2} = x^2, \phi_{3} = x and \phi_{4} = 1$

The data points under consideration are the historical data of v and C$_{p}$ with v = x and C$_{p}$ = y.

This results in the matrix:
$$ 
\begin{bmatrix}
\phi_{0}(x^{(1)}) & \phi_{1}(x^{(1)}) & \phi_{2}(x^{(1)}) & \phi_{3}(x^{(1)}) & \phi_{4}(x^{(1)}) \\
\phi_{0}(x^{(2)}) & .\\
\phi_{0}(x^{(3)})  & & .\\
\phi_{0}(x^{(4)}) & & & .\\
. & & & & .\\
. \\
. \\
\phi_{0}(x^{(37)}) & ... & ... & ... & \phi_{4}(x^{(37)})
\end{bmatrix}
$$

## Matlab implementation
### Calculation of the optimum adjustment

```
v = [3, 3.5, 4, 4.5, 5, 5.5, 6, 6.5, 7, 7.5, 8, 8.5, 9, 9.5, 10, ...
     10.5, 11, 11.5, 12, 12.5, 13, 13.5, 14, 14.5, 15, 15.5, 16, 16.5, ...
     17, 17.5, 18, 18.5, 19, 19.5, 20, 20.5, 21];

Cp = [0.180, 0.280, 0.340, 0.360, 0.380, 0.400, 0.410, 0.430, 0.450, ...
      0.460, 0.460, 0.460, 0.460, 0.440, 0.430, 0.410, 0.400, 0.380, ...
      0.350, 0.330, 0.300, 0.280, 0.250, 0.230, 0.210, 0.190, 0.180, ...
      0.160, 0.150, 0.140, 0.120, 0.110, 0.110, 0.100, 0.090, 0.080, 0.080];

% Adjust polynomial model (grade 4)
p = polyfit(v, Cp, 4);

% The coefficients k0, k1, k2, k3, k4
k0 = p(1);
k1 = p(2);
k2 = p(3);
k3 = p(4);
k4 = p(5);

% Output of the coefficients
disp(['k0 = ', num2str(k0)]);
disp(['k1 = ', num2str(k1)]);
disp(['k2 = ', num2str(k2)]);
disp(['k3 = ', num2str(k3)]);
disp(['k4 = ', num2str(k4)]);
```

Results in:
```
k0 = -1.0588e-05
k1 = 0.00094546
k2 = -0.026546
k3 = 0.25998
k4 = -0.36238
```

### optimum adjustment
$$
f(x) = -0.000010588 \cdot x^4 + 0.00094546 \cdot x^3 - 0.026546 \cdot x^2 + 0.25998 \cdot x - 0.36238
$$

### Plot with direct comparison of historical measured values
![image](https://github.com/user-attachments/assets/045f9272-2498-4156-957d-8c431db5a8db)

### Calculation of the measured error
```
SSE = sum((Cp - Cp_calculated).^2);
```
SSE = 0.0041729
