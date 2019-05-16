# Excitation
It is for now possible generate different kind of signals as a sine wave, a linear chirp and an exponential chirp as defined by the function
```python
@staticmethod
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
*Acquisition is a bit tricky right now because of the synchronization between the input signals and the output signals. It is not yet resolved and to avoid that problem, it is recommended that the input device has one channel of reference.*

After selecting both the input and the output device for the measure and the number of channels, the time of acquisition is needed at the right of the screen as represented in the
<img src="pictures/ScreenCapture.png">
At the end of each measure, the software will automatically generate a .wav output file with respect to the measure name and the angle of the measure as for example
```python
"0deg_MeasureName.wav" .
```

Each of the .wav generated will contain as many channels as selected previously.
