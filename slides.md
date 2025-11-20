---
# try also 'default' to start simple
theme: seriph
# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
background: Fondo.jpg
# some information about your slides (markdown enabled)
title: Welcome to Slidev
info: |
  ## Slidev Starter Template
  Presentation slides for developers.

  Learn more at [Sli.dev](https://sli.dev)
# apply UnoCSS classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
transition: slide-left
# enable MDC Syntax: https://sli.dev/features/mdc
mdc: true
# duration of the presentation
duration: 35min
---

# EXPLOIT WRITER

Yasvir y Yoselin

<div @click="$slidev.nav.next" class="mt-12 py-1" hover:bg="white op-10">
  Press Space for next page <carbon:arrow-right />
</div>

<div class="abs-br m-6 text-xl">
  <button @click="$slidev.nav.openInEditor()" title="Open in Editor" class="slidev-icon-btn">
    <carbon:edit />
  </button>
  <a href="https://github.com/slidevjs/slidev" target="_blank" class="slidev-icon-btn">
    <carbon:logo-github />
  </a>
</div>

<!--
The last comment block of each slide will be treated as slide notes. It will be visible and editable in Presenter Mode along with the slide. [Read more in the docs](https://sli.dev/guide/syntax.html#notes)
-->

---
transition: fade-out
layout: image-right
image: pag.png
---

# QUE ES?
Un exploit writer es un profesional de la
ciberseguridad que se especializa en descubrir
vulnerabilidades en software, hardware o
sistemas, y en crear el código necesario para
aprovecharlas y robar datos.



<style>
h1 {
  background-color: #2B90B6;
  background-image: linear-gradient(45deg, #4EC5D4 10%, #146b8c 20%);
  background-size: 100%;
  -webkit-background-clip: text;
  -moz-background-clip: text;
  -webkit-text-fill-color: transparent;
  -moz-text-fill-color: transparent;
}
</style>

<!--
Here is another comment.
-->

---
transition: slide-up
level: 2
layout: image-right
image: pag2.jpg
---

# Tipos de exploit


Hay tipos como: <br>
<br>
<br>
**Locales**: <br>
**Cliente**: <br>
**Servicio**: <br>
**Hardware**: <br>
**Software y de red**:


<!-- https://sli.dev/guide/animations.html#click-animation -->
<img
  v-click
  class="absolute -bottom-9 -left-7 w-80 opacity-50"
  src="https://sli.dev/assets/arrow-bottom-left.svg"
  alt=""
/>
<p v-after class="absolute bottom-23 left-45 opacity-30 transform -rotate-10">Here!</p>

---
layout: two-cols
layoutClass: gap-16
---

# Como trabaja?
<br>

<br>
Descubre vulnerabilidades.<br>

Desarolla  el exploit <br>

probar y mejorar.<br>

Lo reporta al fabricante lo usa o vende.<br>




---
layout: image-right
image: pag2.jpg
---

# Qué datos pueden robar
<br>

Información personal.<br>
Datos financieros.<br>
Credenciales de acceso.<br>
Registros médicos.<br>
Datos corporativos.<br>




---
level: 2
layout: image-left
image: imagenes.png
---

# Caso de la vida real de “Eternal blue”


<br>

El caso de EternalBlue se refiere a la explotación masiva y global de una vulnerabilidad de software por parte del ransomware WannaCry en mayo de 2017. Esta vulnerabilidad, desarrollada supuestamente por la Agencia de Seguridad Nacional (NSA) de Estados Unidos, permitió que el malware se propagara automáticamente a cientos de miles de sistemas informáticos en más de 150 países. 



---

# Como contraarrestar

1. Mantén tu software siempre actualizado<br>
2. Usa antivirus y firewall actualizados<br>
3. Sé cuidadoso con lo que descargas o instalas<br>
4. Cuidado con el phishing y correos sospechosos<br>
5. Usa un navegador seguro y extensiones confiables<br>
7. Emplea contraseñas fuertes y autenticación de dos factores (2FA)<br>



---
class: px-20
---


---

---


---


---

---

---

---

---

---

---
layout: center
class: text-center
---

