---
layout: center
---

<center>

# Ensemble Models
</center>

---

# Motivation: Linearly Inseparable Data

<br>
<center>
  <figure>
    <img src="/Linearly_inseparable_data_1.png" style="width: 720px; position: absolute">
  </figure>
</center>

---

# Model 1

<br>
<center>
  <figure>
    <img src="/Linearly_inseparable_data_2.png" style="width: 720px; position: absolute">
  </figure>
</center>

---

# Model 2

<br>
<center>
  <figure>
    <img src="/Linearly_inseparable_data_3.png" style="width: 720px; position: absolute">
  </figure>
</center>

---

# Combined Models

<br>
<center>
  <figure>
    <img src="/Linearly_inseparable_data_4.png" style="width: 720px; position: absolute">
  </figure>
</center>

---

# Introduction to Ensemble Learning

<div class="grid grid-cols-[4fr_4fr] gap-30">
<div>

<br>
<br>
<v-clicks depth="2">

* Ensemble models combine several base learners to improve overall prediction accuracy and robustness
  * Base learners are usually **decision trees**

* Ensemble methods can reduce variance, handle model bias, and approximate complex relationships better than single models
</v-clicks>
</div>
<div>
<br>
<v-click at="2">
  <figure>
    <img src="/ensemble_of_fantasy_trees.jpeg" style="width: 350px; position: relative">
    <figcaption style="color:#b3b3b3ff; font-size: 11px;"><span>Image source: Perplexity Pro<br> Prompt: <samp>ensemble of fantasy forest trees playing violins, pipes, and drums, high-quality cartoon, 4K resolution</samp></span>
    </figcaption>
  </figure>
</v-click>
</div>
</div>

---
zoom: 0.95
---

# Why Trees as Base Learners?

<center>
<figure>
  <img src="/int_vs_flex.png" style="width: 430px; position: relative">
  <figcaption style="color:#b3b3b3ff; font-size: 11px;"><br>Based on  <a href="https://www.statlearning.com/">ISLP Fig. 2.7</a>
</figcaption>
</figure>
</center>

* Trees are:
  * Still being interpreted, but a fairly flexible models
  * Computationally feasible w.r.t other flexible models
  * Can handle qualitative and quantitative predictors at once

---

# Strong and Weak Base Learners

<br>
<div class="grid grid-cols-[3fr_4fr_3fr] gap-5">
<div>
<div v-click at="2">
  <figure>
    <img src="/strong_and_weak_dog_meme_1.jpg" style="width: 300px; position: relative; border:3px solid #0099ff">
  </figure>
</div>
</div>
<div>
  <figure>
    <img src="/roc_curve.svg" style="width: 350px; position: relative">
  </figure>
</div>
<div>
<div v-click at="3">
  <figure>
    <img src="/strong_and_weak_dog_meme_2.jpg" style="width: 300px; position: relative; border:3px solid #ff9900">
  </figure>
</div>
</div>
</div>

<div v-click at="4">
    <Arrow x1="303" y1="150" x2="410" y2="230" width=1 color="#0099ff"/>
    <Arrow x1="677" y1="200" x2="603" y2="190" width=1 color="#ff9900"/>
<div style="color:#b3b3b3ff; font-size: 11px;">Images sources:<br> Strong and weak dog meme (left and right)</div>
<div style="color:#b3b3b3ff; font-size: 11px;"><a href="https://upload.wikimedia.org/wikipedia/commons/1/13/Roc_curve.svg">https://upload.wikimedia.org/wikipedia/commons/1/13/Roc_curve.svg</a>(center)</div>
</div>

---

# Stumps as Weak Learners

<div class="grid grid-cols-[3fr_3fr] gap-20">
<div>

#### Stump is 1-level decision tree ($d = 1$)
<br>
<center>

```mermaid {securityLevel: 'loose', theme: 'neutral', scale: 1.0, flowchart: {'htmlLabels': true}}
graph TD

A(<p style="width:70px;height:25px;">Root</p>) --> B(<p style="width:70px;height:25px;">Leaf 1</p>)
A --> C(<p style="width:70px;height:25px;">Leaf 2</p>)
style B fill:#77cc46ff,stroke:#37661bff,stroke-width:4px
style C fill:#77cc46ff,stroke:#37661bff,stroke-width:4px
```
</center>

* A decision boundary based on one feature
* Decision stump is a weak learner
* Building blocks of AdaBoost algorithm

<br>

</div>
<div>
  <figure>
    <img src="/AdaBoost_stump.jpg" style="width: 350px; position: relative border:3px">
    <figcaption style="color:#b3b3b3ff; font-size: 11px;"><span>Image source: Perplexity Pro<br> Prompt: <samp>fantasy style cartoon tree stump, high quality, 4K resolution</samp></span>
    </figcaption>
  </figure>
</div>
</div>

---

# Hidden Strength of Weak Learners

<div class="grid grid-cols-[4fr_3fr] gap-30">
<div>

#### A set of weak learners can be combined into a strong learner
<br>
  <figure>
    <img src="/gravity_falls_gnomes.jpg" style="width: 230px; position: relative">
    <figcaption style="color:#b3b3b3ff; font-size: 11px;"><br>Image source:
    Gravity Falls, animated television series created by Alex Hirsch for Disney Channel and Disney XD (2012-2016)
    </figcaption>
  </figure>
</div>
<div>

<br>

#### This idea is used in the following approaches

<br>
<center>

```mermaid {securityLevel: 'loose', theme: 'neutral', scale: 1.0, flowchart: {'htmlLabels': true}}
graph TD

A(<p style="width:200px;height:25px;">Ensemble Models</p>) --> B(<p style="width:70px;height:25px;">Bagging</p>)
A --> C(<p style="width:70px;height:25px;">Boosting</p>)
B --> D(<p style="width:70px;height:50px;">Random<br>Forests</p>)
A --> F(<p style="width:70px;height:25px;">Stacking</p>)
```
</center>
</div>
</div>