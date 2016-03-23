# What is asf? #
ASF stands for A Simple Framework for presenting visual, auditory, and tactile stimuli in behavioral experiments. ASF simplifies the experimenter’s task of programming such experiments using the Psychophysics Toolbox www.psychtoolbox.org and Matlab. 

## asf is a realtime slideshow player ##
ASF can be used as a slideshow player with  precise timing. An experimental trial consists of showing a set of slides, each with its own specified duration, and a time-window within which you check for responses by the participant.
![ObjectTrial](https://asf.googlecode.com/hg/documentation/wiki/simple.gif)
## asf is a realtime slideshow player with drawing capabilities of its own ##
However, the slideshow aproach is limited. Sometimes an experiment would require too many slides to be prepared. This is not only tedious, but it can also lead to technical problems because fast graphics memory is limited, and having to load too many images can jeopardize all efforts of good timing because the computer has to move images between the graphics memory and standard memory.
![Coherent Motion](https://github.com/jvschw/asf/blob/master/documentation/wiki/myCMOT.gif)
![https://github.com/jvschw/asf/blob/master/documentation/wiki/myCMOT.gif](https://github.com/jvschw/asf/blob/master/documentation/wiki/myCMOT.gif)
An example would be random dot kinematograms. There are simply too many stimuli for preparing everything offline.
For situations like this, asf allows you to plug-in your own code, which takes care of rendering the stimuli under program-control. The idea is that you still have a simple slideshow going, but that your program adds items to each slide.
Although this requires programming from the user, you are not left alone. asf comes with a template function, which is easy to enhance for your purposes. The [tutorial section](Tutorials.md) also contains examples for this.

## asf scales with expertise ##
Finally, you can program some intelligence into your plugin-code. For example you want to program a gaze contingent window or you want to extinguish a stimulus if a participant makes a saccade. All of this is possible without having to start from scratch, and we hopefully will be able to put some example code about this on the webpage. Users are invited to contribute code, too.

After this intro, maybe you want to look at this presentation [asfIntro](https://asf.googlecode.com/hg/documentation/wiki/Lecture%200%20ASF%20short%20intro.ppt) for an overview.