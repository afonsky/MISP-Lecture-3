---
theme: seriph
addons:
  - "@twitwi/slidev-addon-ultracharger"
addonsConfig:
  ultracharger:
    inlineSvg:
      markersWorkaround: false
    disable:
      - metaFooter
      - tocFooter
background: /logo/mountain.jpg
highlighter: shiki
routerMode: hash
lineNumbers: false

css: unocss
title: AI in Particle Physics (Practical Course)
subtitle: Trees and Ensembles
date: 27/02/2026
venue: HSE
author: Alexey Boldyrev
---

<br>
<br>

# <span style="font-size:28.0pt" v-html="$slidev.configs.title?.replaceAll(' ', '<br/>')"></span>
# <span style="font-size:32.0pt" v-html="$slidev.configs.subtitle?.replaceAll(' ', '<br/>')"></span>
# <span style="font-size:18.0pt" v-html="$slidev.configs.author?.replaceAll(' ', '<br/>')"></span>

<span style="font-size:18.0pt" v-html="$slidev.configs.date?.replaceAll(' ', '<br/>')"></span>


<style>
  :deep(footer) { padding-bottom: 3em !important; }
</style>


---
src: ./slides/0_introduction.md
---

---
src: ./slides/2_trees.md
---

---
src: ./slides/3_ensembles_intro.md
---

---
src: ./slides/4_bagging.md
---

---
src: ./slides/5_boosting.md
---

---
src: ./slides/0_end.md
---
