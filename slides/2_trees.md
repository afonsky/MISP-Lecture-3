# Trees: The Big Picture

<div class="grid grid-cols-[3fr_2fr] gap-5">
<div>

<v-clicks depth="2">

* A decision tree **partitions** the feature space<br> into **regions** (rectangles)
* Each region gets a **simple prediction**:
	* **Regression**: average of $y$ values in that region
	* **Classification**: majority class in that region
* Built using **binary recursive splitting**<br> (one feature, one threshold at a time)
* The key question at each node:<br>
	> *"Which feature and split value best separates the data?"*
* Prediction: find which region $R_m$ the new observation falls into → output $c_m$

</v-clicks>
</div>
<div>
<v-click at="1">
    <figure>
    <img src="/ESL_figure_9.2_top.png" style="width: 420px !important">
  </figure>
</v-click>

<br>
<br>
<v-click at="7">
    <figure>
    <img src="/ESL_figure_9.2_bottom.png" style="width: 420px !important">
    <figcaption style="color:#b3b3b3ff; font-size: 11px;"><br>Image source:
      <a href="https://hastie.su.domains/ElemStatLearn/printings/ESLII_print12.pdf#page=325">ESL Fig. 9.2</a>
    </figcaption>
  </figure>
</v-click>
</div>
</div>

---
zoom: 0.93
---

# Cost Complexity Pruning

### Strategy: Grow a full tree, then **prune** it back

<v-clicks depth="2">

* **Step 1**: Grow a large tree $T_0$ (possibly overfitting)
* **Step 2**: Find the best subtree by **penalizing complexity**: $C_\alpha(T) = \sum\limits_{m=1}^{|T|} \mathrm{RSS}_m + \alpha \cdot |T|$, where:
	* $|T|$ = number of leaves (tree size)
	* $\alpha \geq 0$ = complexity penalty (like $\lambda$ in Lasso/Ridge!)
	* Small $\alpha$ → large tree (overfit) | Large $\alpha$ → small tree (underfit)
* **Step 3**: Use **cross-validation** to choose optimal $\alpha$
<br>

* **Weakest link pruning**: sequentially collapse nodes that hurt performance the least

</v-clicks>
<br>
<v-click>

> *Think of it as regularization for trees: just like Ridge/Lasso penalize large coefficients, pruning penalizes large trees.*

</v-click>

<!--
Josh Starmer explains pruning as "growing a tree that's too big, then trimming it back." The analogy to regularization (which students already know) makes this click immediately. The alpha parameter plays the same role as lambda in Ridge/Lasso.
-->

---
zoom: 0.90
---

# Feature Importance

### Trees naturally tell you which features matter most!
<br>
<div class="grid grid-cols-[7fr_4fr] gap-5">
<div>

<v-clicks depth="2">

* **Idea**: features used for splits near the **top** of the tree<br> **are more important**
* **Formally**: sum the impurity decrease across all nodes where feature $j$ was used, weighted by the number of samples:
	* $\mathrm{FI}_j = \sum\limits_{\mathrm{node} \in T(j)} N_{\mathrm{node}} \cdot \Delta I_{\mathrm{node}}$
* **In practice** (`sklearn`):
	* `tree.feature_importances_` gives normalized importance scores
	* Very useful for **feature selection**<br> and **data understanding**

</v-clicks>
</div>
<div>
    <figure>
    <img src="/ISLP_figure_8.9.png" style="width: 340px !important">
        <figcaption style="color:#b3b3b3ff; font-size: 11px;"><br>Image source:
      <a href="https://hastie.su.domains/ISLP/ISLP_website.pdf.download.html">ISLP Fig. 8.9</a>
    </figcaption>
  </figure>
</div>
</div>

* **Caveat**: biased toward features with many unique values (high [cardinality](https://en.wikipedia.org/wiki/Cardinality))
<!--
Sebastian Raschka highlights that tree-based feature importance is one of the simplest ways to understand your data. But be careful: correlated features can "steal" importance from each other. Permutation importance is a more robust alternative.
-->

---
zoom: 0.85
---

# Single Decision Trees Limitations

1. High Variance: The Achilles Heel of Trees

<br>

2. Trees Lack Smoothness of the Prediction Surface

<div class="grid grid-cols-[3fr_3fr_3fr]">
<div>
<br>
<br>
<br>

* In classification with 0-1 loss
	* This is not a problem

* In **regression setting**:

	* Can be problematic,<br> where the underlying function<br> is smooth
</div>
<div>
<br>
	<figure>
    <img src="/Decision_Trees_regression_1.png" style="width: 250px !important">
    <br>
    <img src="/Decision_Trees_regression_2.png" style="width: 250px !important">
  	</figure>
</div>
<div>
<br>
	<figure>
    <img src="/Decision_Trees_regression_3.png" style="width: 250px !important">
    <br>
    <img src="/Decision_Trees_regression_4.png" style="width: 250px !important">
    <figcaption style="color:#b3b3b3ff; font-size: 11px;"><br>Images source:
      <a href="https://bradleyboehmke.github.io/HOML/DT.html">https://bradleyboehmke.github.io/HOML/DT.html</a>
    </figcaption>
  	</figure>
</div>
</div>

<!--
Yaser Abu-Mostafa teaches: the bias-variance tradeoff is THE central concept in machine learning. Trees are a perfect illustration — full trees have zero bias but enormous variance. Ensemble methods (bagging, boosting) are essentially variance-reduction techniques applied to trees.
-->
