## Introduction

Simple and fast sidebar skeleton is build on Bootstrap. So you should be aware of how Bootstrap itself is used.
The advantage is also knowledge of sass, npm, grunt.

## CSS

**First we insert the cascading styles in the header.**

```html
<!-- external css that requires sidebar -->
<link rel="stylesheet" href="node_modules/bootstrap/dist/css/bootstrap.css">

<!-- sidebar css -->
<link rel="stylesheet" href="dist/css/sidebar.css">
```

## JS

**Place the following script s near the end of your pages, right before the closing body tag.**

```html
<!-- external js that requires sidebar -->
<script src="node_modules/jquery/dist/jquery.js"></script>
<script src="node_modules/bootstrap/dist/js/bootstrap.bundle.js"></script>

<!-- sidebar js -->
<script src="dist/js/sidebar.menu.js"></script>
```
