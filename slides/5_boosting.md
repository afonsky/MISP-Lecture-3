---
zoom: 0.95
---

# What is Boosting?

#### **Boosting** is yet another approach for improving the predictions resulting from a decision tree

<div class="grid grid-cols-[3fr_3fr] gap-20">
<div>
<br>
  <figure>
    <img src="/Ensemble_models-Boosting.drawio.svg" style="width: 430px; position: relative">
  </figure>
</div>

<div>

#### How does boosting works:
<div class="bg-orange-100">

1. Train weak learners sequentially
1. Adjust weights
1. Aggregate predictions
</div>
<br>

* Data reweighting is based on residuals
* Final classifier is weighted sum of the individual classifiers
</div>
</div>
<br>

<div class="grid grid-cols-[3fr_3fr] gap-70">
<div>

#### Advantages of boosting:
<div class="bg-green-100">

* Reduces both bias and variance
* Works well with weak learners
</div>
</div>

<div>

#### Drawbacks of boosting:
<div class="bg-red-100">

* Sensitive to outliers
* Computationally expensive
</div>
</div>
</div>

---

# Hyperparameters of Boosting

<div class="grid grid-cols-[3fr_4fr] gap-20">
<div>

* The number of trees $B$

* The shrinkage parameter $\lambda$<br> (a small positive number)
  * Controls the rate<br> at which boosting learns

* The number $d$ of splits in each tree<br> (a.k.a. *interaction depth*)
  * Controls the complexity<br> of the boosted ensemble
</div>
<div>
<br>
  <figure>
  <img src="/ISLP_figure_8.11.svg" style="width: 500px !important">
  <figcaption style="color:#b3b3b3ff; font-size: 11px;"><br>Image source:
    <a href="https://www.statlearning.com/">ISLP Fig. 8.11</a>
  </figcaption>
  </figure>
</div>
</div>