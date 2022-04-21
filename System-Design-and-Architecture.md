# System Architecture

The algorithm uses additive synthesis to resynthesize the unmuted sound from the muted sound.

## Analysing Muted and Unmuted Sounds
The practice mute used to generate the sound samples generally removed all the harmonics of the trombone excluding the first and second harmonic. Figure 1 shows an example of the impact of the mute on one note. Notice that the 3rd, 4th and 5th harmonics are no longer present in the muted sound. Furthermore, it also tends to emphasise the second harmonic over the first harmonic in comparison to the unmuted sound. 

![FFT of F](https://github.com/aburt2/trombone_unmuter/blob/main/Images/fft/f.png)
Figure 1: FFT of muted and unmuted Trombone sample playing Concert F, notice that the second harmonic is more prominent in the frequency spectrum of the muted note and the third, fourth, and third harmonics are greatly attenuated

### Linear System estimation
MATLAB's system identification toolbox was used to estimate a transfer function model and a state space model for the mute in an attempt to unmute the trombone sound. However, as the mute completely removes several frequency components linear systems are unable to properly recreate the sound. The linear systems tended to emphasise the first harmonic while either substantially degrading the sound or not changing it substantially.

## Algorithm Structure
Figure 2 shows the structure of the unmuting algorithm. The unmuted trombone sound is passed through either a state space model or a transfer function model in order to emphasise the fundamental frequency. The sample is cut into windows of size N as specified by the user (default is 4096). For each window the fundamental frequency is estimated using MATLAB's pitch function from the Audio Toolbox. The pitch is then used to add the missing frequencies with additive synthesis. The amplitudes of each frequency is determined by the analyseSystem.m function. The average amplitude ratio between frequencies is estimated by averaging the amplitude ratios of each note in a Bb chromatic scale. 

![System architecture](https://github.com/aburt2/trombone_unmuter/blob/main/Images/system_architecture.png)

## Results
The current model is able to reproduce mostly reproduce lower samples of a trombone within the chromatic scale of the test notes, with the exception of G and Gb where the pitch estimator frequently fails to identify the note.
