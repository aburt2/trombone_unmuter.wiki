# Welcome to the trombone_unmuter wiki!

This project aims to take samples from a muted trombone and attempt to unmute them using additive synthesis. The unmute.m script analyses the provided test sounds and then unmutes a selected sound sample. 

## Project Goals
1. Analyze Muted and Unmuted Trombone sounds to compare the difference between the two sounds.
2. Attempt linear methods to unmute the sound (digital filter, state space model)
4. Design an algorithm to take a muted trombone sound sample and unmute it.

## Current State
The current model is able to reproduce mostly reproduce lower samples of a trombone within the chromatic scale of the test notes, with the exception of G and Gb where the pitch estimator frequently fails to identify the note. For more complex samples the inaccuracies in the pitch estimation and the low quality of the additive synthesis are easier to notice.

### Challenges
1. Reliably estimating the fundamental pitch
2. Modelling the impact of the mute on the trombone sound
3. Resynthesizing a convincing trombone sound

