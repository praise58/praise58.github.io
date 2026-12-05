---
name: Comparing performance in easy vs. hard memory tasks
tools: [Python, Altair, vega-lite]
image: assets/pngs/Schematic-overview-of-N-back-spatial-task-The-N-back-spatial-task-consists-of-two.png
description: Interactive visualization of how accuracy and reaction time change between an easy and a hard memory task.
custom_js:
  - vega.min
  - vega-lite.min
  - vega-embed.min
  - justcharts 
---

### By Praise Kim


## What is an n-back? 

Below, I visualize data from a task called an n-back in which people saw a sequence of objects appearing at different locations and must say whether the latest object's location matches the object's location from either 1 or 3 trials earlier. Remembering an object's location 1 trial earlier is easier than remembering an object's location 3 trials earlier, so this task measures how well subject's can remember information in short-term memory. 25 people in the study completed both the hard and easy memory task. Because this study used an object's location, it's a spatial n-back. There are other types of n-back that use the same idea but different types of stimuli, like letters or number. Later, I visualize n-back data that uses letters.

## Variables measured
Variables measured include 1) the average speed the participant responded that the current object's location does or doesn't match the object's location 1 or 3 frames back and 2) how accurate that participant was for the location memory task.

Speed and accuracy were measured for the letter n-back later on, too.

## 1. Main dataset
### Accuracy and reaction time tradeoff in a spatial n-back

Click and drag a box in the scatterplot to select people and show a summary bar chart showing how accurate they were in the spatial n-back!

<vegachart schema-url="{{ site.baseurl }}/assets/json/final_nback_everything.json" style="width: 100%"></vegachart>

The scatterplot on the left shows one dot per person. Dots further right got slower on the harder game, and dots lower down got less accurate on the harder game. The dashed orange line marks no change in speed across harder and easy games. Dots to its left signify people who got faster in the harder game, and dots to its right got slower signify people who got slower in the harder game. 

How do reaction time and accuracy change when subjects are listening to vexing music or calming music when doing an n-back?

## 2. Contextual datasets

The following shows accuracy and reaction time from an n-back that tests memory for a sequence of letters instead of object locations! Same idea, different stimulus.

### N-back accuracy across vexing and calming music
<vegachart schema-url="{{ site.baseurl }}/assets/json/final_nback_context_accuracy.json" style="width: 100%"></vegachart>
Each bar shows the group average, and each black dot is one participant. On the easy 1-back, people answered about 85% of trials correctly. On the hard 3-back, that dropped to about 60%. This matches what we saw in the main data: the harder game costs accuracy. The type of music made almost no difference to accuracy. The blue and orange bars are nearly the same height in both games. I used two clearly different colors because "Calming" and "Vexing" are two separate categories rather than a scale from low to high.

### Reaction time across calming and vexing music

<vegachart schema-url="{{ site.baseurl }}/assets/json/final_nback_context_rt.json" style="width: 100%"></vegachart>

Reaction time tells a second story. People responded more slowly on the hard 3-back than on the easy 1-back, which fits the idea that harder memory work takes more time. People who heard vexing music also responded faster in both games than people who heard calming music, though the dots show a lot of spread between individuals. With only 5 participants, I would treat this as an interesting hint and not a firm conclusion. In both charts I started the vertical axis at zero so that the bar heights can be compared fairly. Trials where a person did not respond were left out of the reaction time averages, but they were counted as wrong answers in the accuracy chart.

## 3. Putting it together

Across both studies, the hard game was harder in the same way: accuracy went down and responses took longer. The main data adds a more personal lesson, that people vary in how they handle the extra difficulty. Some give up speed to stay accurate, and others do the reverse. The music study suggests that the background around a task might shift how fast we respond, even when it does not change how many answers we get right. A larger study would be needed to find out if that is really true.

## Interactivity discussion

The main scatterplot uses an interval selection (the "box" you drag). Selecting people in the scatterplot filters the bar chart, the count of selected people, and the summary statistics on its right, so you can compare any group of people with everyone else without needing to read a table of 25 rows. This is more useful than a fixed chart because the interesting question is which kinds of people handle the hard task in different ways, and the box lets you ask that question yourself.

## Sources and notes
Main dataset: Behavioral data from a spatial n-back task with 25 participants (accuracy and reaction time for 1-back and 3-back). [Available at:](https://www.psycharchives.org/en/item/95f683ad-1956-49b6-b15e-60d56b60b98e).

Contextual dataset: Multimodal n-back task with music, behavioral data. PhysioNet. [Available at:](https://physionet.org/content/multimodal-nback-music/1.0.0/Behavioral_data/#files-panel). The files are separated by participant, so I combined them into one table. Only 5 participants (each with a Calming and a Vexing file) are in my version.

Contextual visualizations: both contextual charts (accuracy and reaction time by music type) were made by me in Python with Altair. The code is in the notebook linked under "The Analysis" below.

Image: see the link at the top of this page.

Data & Analysis Links
<div class="left"> {% include elements/button.html link="https://www.psycharchives.org/en/item/95f683ad-1956-49b6-b15e-60d56b60b98e" text="The Data" %} </div> <div class="right"> {% include elements/button.html link="https://github.com/praise58/praise58.github.io/blob/main/python_notebooks/final_visualization_public.ipynb" text="The Analysis" %} </div