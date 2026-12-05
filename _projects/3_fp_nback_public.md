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

photo taken from [this link](https://www.researchgate.net/figure/Schematic-overview-of-N-back-spatial-task-The-N-back-spatial-task-consists-of-two_fig2_345545580).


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

This second visualization compares the 10 individual ego subnetworks by total user count while simultaneously encoding how tightly interconnected each subnetwork's members are. In this bar chart, each ego subnetwork (`ego_label:N`) is encoded on the x-axis as a nominal category sorted in descending order by size, subnetwork population (`total_members:Q`) is encoded on the y-axis as a quantitative variable, and the average friend count within each subnetwork (`mean_degree:Q`) is mapped to a color scale using the `viridis` colormap. I selected `viridis` because it is perceptually uniform and colorblind-safe, allowing viewers to see immediately that larger subnetworks (such as Ego 107 and Ego 1684) do not necessarily have the highest average internal connectivity compared to denser, mid-sized clusters like Ego 1912. To construct this dataset in Python, each node was assigned to its primary ego network using a minimum-ID grouping rule over edges incident to the 10 ego centers, followed by a `.groupby().agg()` summary computing total members, mean degree, and maximum degree per subnetwork.

### N-back reaction time across vexing and calming music
<vegachart schema-url="{{ site.baseurl }}/assets/json/final_nback_context_rt.json" style="width: 100%"></vegachart>

## Interactivity Discussion

To go beyond standard pan and zoom, both visualizations incorporate targeted Altair selection mechanisms that clarify overlapping network patterns. In the first plot, an interactive `binding_select` dropdown menu (`ego_select`) filters the entire degree histogram by individual ego subnetwork (`ego_label`), allowing the viewer to isolate how a single user's friend circle compares against the global right-tailed distribution without visual clutter. In the second plot, a `selection_point` click interaction (`bar_select`) paired with conditional opacity dims unselected bars to 35% opacity while keeping the clicked subnetwork at full brightness alongside rich hover tooltips, making it much easier to compare specific subnetworks side-by-side.


## Data & Analysis Links

<div class="left">
{% include elements/button.html link="https://snap.stanford.edu/data/ego-Facebook.html" text="The Data" %}
</div>

<div class="right">
{% include elements/button.html link="https://github.com/praise58/praise58.github.io/blob/main/python_notebooks/hw5_ego_facebook.ipynb" text="The Analysis" %}
</div>
