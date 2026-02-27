---
zoom: 0.78
---

# Summary

<v-clicks depth="2">

### Single **Trees**:

<div class="grid grid-cols-[5fr_5fr] gap-10">
<div>

✅ **Strengths**:

* Highly interpretable ("white box")
* Handles mixed feature types
* Captures nonlinear relationships and interactions
* Built-in feature importance
</div>
<div>

❌ **Weaknesses**:

* High variance
* Predictions are **not smooth** (step functions)
* **Cannot extrapolate** beyond training data range
* Greedy algorithm — no global optimum guarantee
</div>
</div>
</v-clicks>

<br>
<v-click>

### Trees can be combined into **Ensembles**:

* Bagging, Random Forests
* Boosting

### Ensemble of trees keep about state-of-the-art performance for tabular data for 20 years!
</v-click>

<br>

<v-click>

### What's next

* 🔬 **Practical session** — implement tree-based methons on HEP datasets
* 🏆 **Kaggle Competition** — prove your skills in HEP problem
* 📚 **Next lectures** — Deep Learning
</v-click>

---
layout: end
hideInToc: true
---

---
layout: center
---

<center>

# Backup Slides
</center>

---

# Map of Estimators (Models) in Sklearn
<style>
.slidev-layout {
  font-size: 1.1em
}
</style>

<div class="grid grid-cols-[5fr_2fr] gap-15]">
<div>
<figure>
  <img src="/ml_map.png" style="width: 680px !important">
  <figcaption style="color:#b3b3b3ff; font-size: 9px;">Image source: <a href="https://scikit-learn.org/1.4/tutorial/machine_learning_map/index.html">https://scikit-learn.org/1.4/tutorial/machine_learning_map/index.html</a>
  </figcaption>
</figure>
</div>
<div>


* **Supervised**:
  * Regression
  * **Classification**
* Unsupervised:
  * Clustering
  * Dimensionality reduction
* Other:
  * Reinforcement learning
  * Semi-supervised
</div>
</div>

---
zoom: 0.9
---

# ML Models in HEP

### To use ML we need to implement a **mathematical model**<br> — the choice depends on the **task** and the **data**

<br>

<div class="grid grid-cols-2 gap-10 mt-2">
<div>

### Most common tasks & models in HEP

| Task | Models |
|---|---|
| **Regression / Classification** (tabular) | LM, GLM, BDT, XGBoost, NN, Ensemble |
| **Classification** (visual) | CNN, ViT |
| **Dimensionality reduction** | SVD (PCA) |
| **Detector Simulation** | VAE, GAN |

</div>
<div>

### Categorization by learning type

**Supervised**<br> <small>(needs labelled data:<br> Learning → Testing → Validation → Prediction → Inference)</small>
- Classification
- Regression

**Unsupervised**<br> <small>(data without known structure / labels)</small>
- Clustering
- Dimensionality reduction

</div>
</div>

---

# Multiway Splits

* In a **binary tree** we build a split $X_j < c$

* In **multiway** split observations based on intervals $[c_{i-1}, c_i)$

<div class="grid grid-cols-[3fr_2fr]">
<div>
<br>
<br>

* Disadvantage:
	* Split is too fast
	* Relatively shallow depth<br> dangers overfitting (difficult to control)

<br>
<br>

* Used relatively rarely
</div>
<div>
<br>
	<figure>
    <img src="/How_is_Splitting_Decided_for_Decision_Trees.png" style="width: 400px !important">
    <figcaption style="color:#b3b3b3ff; font-size: 11px;"><br>Image source:
      <a href="https://www.displayr.com/how-is-splitting-decided-for-decision-trees">www.displayr.com/how-is-splitting-decided-for-decision-trees</a>
    </figcaption>
  	</figure>
</div>
</div>

---

# Patient Rule Induction Method a.k.a Bump Hunting

<!-- * PRIM also looks for a rectangle with high average response -->
<div class="grid grid-cols-[4fr_3fr] gap-1">
<div>

* Top-down approach:
	1. Start with all observations 
	2. Greedy edge (**face**) **compression**:
		* Seek edge that maximizes box’s mean after side is trimmed (**peeled off**) by $\alpha$ fraction
		* Compress edges till box converges to a bump (area with high mean)
	3. Pasting (opposite to compression):
		* Expand any edge that increases the new box’s mean
</div>
<div>
<br>
	<figure>
    <br>
    <img src="/ESL_figure_9.7.png" style="width: 400px !important">
    <figcaption style="color:#b3b3b3ff; font-size: 11px;"><br>Image source:
      <a href="https://hastie.su.domains/ElemStatLearn/printings/ESLII_print12.pdf#page=338">ESL Fig. 9.7</a>
    </figcaption>
  	</figure>
</div>
</div>

* The final model has **interpretable** rules: $a_1 \leq X_1 < b_1, a_2 \leq X_2 < b_2, ...$
* PRIM also looks for a rectangle with high average response

---

# Strong and Weak Base Learners

* Let:
  * $\textcolor{green}{\delta} \in (0, 1)$ be **tolerance of uncertainty**
  * $\textcolor{orange}{\epsilon} \in (0, 1)$ be **tolerance in inaccuracy**
  * $\textcolor{violet}{\gamma} \in (0, \frac{1}{2})$ be **achievable improvement in accuracy**
<br>

* Then for any choice of $\textcolor{green}{\delta}$, $\textcolor{orange}{\epsilon}$, we have some $m = m_{\mathcal H}(\textcolor{green}{\delta}, \textcolor{orange}{\epsilon}) \in \N$ such that,<br> after learning on
at least $m$ i.i.d. samples from the true distribution, we have:

<br>
<div class="grid grid-cols-[3fr_3fr] gap-5">

<div>
<center>

### for **weak learner**

</center>
<br>

#### $\mathbb{P} \big(\mathrm{Accuracy}(f) > \textcolor{violet}{\frac{1}{2} + \gamma}\big) \geq \textcolor{green}{1 - \delta}$
</div>

<div>
<center>

### for **strong learner**
</center>
<br>

#### $\mathbb{P} \big(\mathrm{Accuracy}(f) > \textcolor{orange}{1 - \epsilon}\big) \geq \textcolor{green}{1 - \delta}$
</div>
</div>
<br>

##### Based on [https://cs229.stanford.edu/cs229-notes-decision_trees.pdf](https://cs229.stanford.edu/cs229-notes-decision_trees.pdf)


---
zoom: 0.9
---

# Out-of-Bag Error Estimation in Bagging

#### The **Out-of-Bag (OOB)** set is all data not chosen in the bootstrap process 

<br>
  <figure>
    <img src="/Ensemble_models-Out-of-Bag.drawio.svg" style="width: 620px; position: relative">
  </figure>

<br>

* OOB in bagging ensembles:
  * Offers a nearly unbiased estimate of generalization error when using enough trees
  * No need for a separate validation set or cross-validation, saving computational resources
  * Commonly used for model evaluation, hyperparameter tuning, and feature selection
    * Particularly efficient for large datasets
