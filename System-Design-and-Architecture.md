# System Architecture

The algorithm uses additive synthesis to resynthesize the unmuted sound from the muted sound.

## Analysing Muted and Unmuted Sounds
The practice mute used to generate the sound samples generally removed all the harmonics of the trombone excluding the first and second harmonic. Figure 1 shows an example of the impact of the mute on one note. Notice that the 3rd, 4th and 5th harmonics are no longer present in the muted sound. Furthermore, it also tends to emphasise the second harmonic over the first harmonic in comparison to the unmuted sound. 

![FFT of F](https://github.com/aburt2/trombone_unmuter/blob/main/Images/fft/f.png)
Figure 1: FFT of muted and unmuted Trombone sample playing Concert F, notice that the second harmonic is more prominent in the frequency spectrum of the muted note and the third, fourth, and third harmonics are greatly attenuated

### Linear System estimation
MATLAB's system identification toolbox was used to estimate a transfer function model and a state space model for the mute in an attempt to unmute the trombone sound. However, as the mute completely removes several frequency components linear systems are unable to properly recreate the sound. The linear systems tended to emphasize the first harmonic while either substantially degrading the sound or not changing it substantially.

## Algorithm Structure
Figure 2 shows the structure of the unmuting algorithm. The unmuted trombone sound is preprocessed to remove noise. The sample is cut into windows of size N as specified by the user (default is 4096). For each window the fundamental frequency is estimated using MATLAB's pitch function from the Audio Toolbox. The pitch is then used to add the missing frequencies with additive synthesis. The amplitudes of each frequency is determined by the analyseSystem.m function. The average amplitude ratio between frequencies is estimated by averaging the amplitude ratios of each note in a Bb chromatic scale. The synthesized sound is added to the original muted sample and can be saved as a .wav file or played by MATLAB.

![System architecture](https://github.com/aburt2/trombone_unmuter/blob/main/Images/system_architecture.png)
Figure 2: Block diagram of the unmuting algorithm

### Parameters
#### analyseSystem Parameters
**Inputs**
- audioPath: Path to the parent folder where all your audio where your muted and unmuted audio is stored. Make sure that the muted and unmuted audio are stored in folders names muted and unmuted respectively
- freqnum: Number of sinusoids you want to add for the additive synthesis
- threshold: Minimum threshold value for peak detection
- linModelSpecs: Structure containing information for linear model estimation
   - estimateLinear: boolean used to determine if linear model is estimated
   - estimator: type of linear model to estimate (ssestimator, or tfestimator)
   - maxIterations: maximum number of iterations MATLAB can use to estimate the model
   - order: order of the model (note higher orders require more time to estimate)
- saveModel: boolean used to determine if you save the model info as a .mat file

**Outputs** 
- tromboneInfo: structure containing results of the analysis
   - freqValueRatioInfo: Container, with the ratios between frequency peaks
   - freqValueInfo: Container, with the frequency values of the maximum peaks
   - freqAmpMap: Container with the amplitude ratios between frequency peaks
   - freqAmpRatioInfo: Average amplitude ratios between frequency peaks
   - gain: average gain between unmuted and muted sounds
- lastThreshold: threshold used for last run of the analyseSystem (used to automatically rerun the analysis if changed)
- lastFreqNum: freqnum used for last run of the analyseSystem (used to automatically rerun the analysis if changed)

#### unmuteTrombone parameters
**Inputs**
- mutedSound: array of a muted trombone sound
- fs: sampling frequency
- tromboneInfo: structure containing results of the analysis
   - freqValueRatioInfo: Container, with the ratios between frequency peaks
   - freqValueInfo: Container, with the frequency values of the maximum peaks
   - freqAmpMap: Container with the amplitude ratios between frequency peaks
   - freqAmpRatioInfo: Average amplitude ratios between frequency peaks
   - gain: average gain between unmuted and muted sounds
- clipSize: window size
- w: clipSizex1 array representing the window
- olap: overlap between windows as a percentage
- mix: ratio between muted sound and addative synthesis (mix = 1, means only the muted sound gets outputted)
- outputSound: boolean used to determine if the sound is outputted
- savePth: save location of the output sound
- saveSound: boolean used to determine if the sound is saved

**Outputs**
- unmutedSound: array of the unmuted Sound
- fs: sampling frequency
