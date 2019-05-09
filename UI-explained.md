# Excitation
It is possible to set different kinds of excitation signals $s$ as
$$ s[n] =  \cos(\frac{2 \pi (f_0 e^{beta t} - f_0)}{ beta})$$

```python
def set_excitation(SIGNAL_TYPE, A, t, *F):
    if SIGNAL_TYPE == 'Sine':
        signal = np.sin(2 * np.pi * F[0]* t)
    elif SIGNAL_TYPE == 'Linear Sweep':
        alpha = (F[1] - F[0])/t[-1]
        signal = np.cos(np.pi * alpha * t**2 + 2 * np.pi * F[0] * t)
    elif SIGNAL_TYPE == 'Exponential Sweep':
        beta = (np.log(F[1]) - np.log(F[0])) / t[-1]
        signal = np.cos(2 * np.pi * (F[0] * np.exp(beta * t) - F[0]) / beta)
    return  A*signal
```
# Acquisition
