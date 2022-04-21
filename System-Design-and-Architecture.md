# System Architecture

The algorithm uses additive synthesis to resynthesize the unmuted sound from the muted sound.

## Analysing Muted and Unmuted Sounds
The practice mute used to generate the sound samples generally removed all the harmonics of the trombone excluding the first and second harmonic. Figure 1 shows an example of the impact of the mute on one note. Notice that the 3rd, 4th and 5th harmonics are no longer present in the muted sound. Furthermore, it also tends to emphasise the second harmonic over the first harmonic in comparison to the unmuted sound.

### Linear System estimation
MATLAB's system identification toolbox was used to estimate a transfer function model and a state space model for the mute in an attempt to unmute the trombone sound. However, as the mute completely removes several frequency components linear systems are unable to properly recreate the sound. The linear systems tended to emphasise the first harmonic while either substantially degrading the sound or not changing it substantially.

## Algorithm Structure
Figure 2 shows the structure of the unmuting algorithm. The unmuted trombone sound is passed through either a state space model or a transfer function model in order to emphasise the fundamental frequency. The sample is cut into windows of size N as specified by the user (default is 4096). For each window the fundamental frequency is assumed to be the maximum peak of the 