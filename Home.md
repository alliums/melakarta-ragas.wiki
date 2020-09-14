### melakarta-ragas is currently still under development.

This means that the files will likely change substantially in the future.
Possible upcoming changes include:

1. Removing terminal notes (2/1)
2. Reformatting ratios 1 and 2 to 1/1 and 2/2
3. Improvement of the translation script

Depending on how the testing of the files goes.

### translation script

The script is currently very limited. It can basically just translate rigidly formatted notes from a text file to another text file.

The next implementation will include:

1. Output to formatted .scl file
2. Support for name and scale as part of input and output

..So essentially automate the remaining steps. This will make it so that the most tedious part of translation will be getting the inputs.

lofty future goals for the translator:
1. Multiple different ratio systems
2. Support for unusual microtonal notes (N4 etc) 
4. Create directories to hold and organize the files.
3. a GUI.
4. Expand to non-Carnatic music?

### tl;dr
This is a collection of Carnatic (South Indian) musical scales expressed as frequency ratios in .scl (Scala music software) format.

Ultimate goal is to translate the ragas into into .scl format and interval notation, and to provide them all in one (or more) bundle(s).
The idea for this project came from modular sequencers like the Mutable Instruments Yarns, Expert Sleepers Disting, and other devices which use .scl format to sequence scales. 
I wanted to be able to use a wider variety of Carnatic scales to control resonators and generate patterns.
melakarta-ragas was done first because its ragas have a very simply and consistent format, and the falling pattern is the same as the rising pattern.

https://en.wikipedia.org/wiki/Melakarta
