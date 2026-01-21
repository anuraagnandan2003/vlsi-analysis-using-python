import numpy as np
import matplotlib.pyplot as plt

# Number of samples
samples = 1000

# W/L ratios (from 1 to 20)
WL = np.linspace(1, 20, samples)

# Constant (technology dependent)
k = 10

# Delay calculation
delay = k / WL

# Plot graph
plt.figure()
plt.plot(WL, delay)
plt.xlabel("W/L Ratio")
plt.ylabel("Delay (ns)")
plt.title("Transistor W/L Ratio vs Delay in CMOS Gate")
plt.grid(True)
plt.show()
