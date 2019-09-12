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
<script src="dist/js/sidebar.js"></script>
```

## HTML

```html
<header>
	<nav class="navbar navbar-expand-md navbar-dark bg-dark sticky-top">

		<!-- title -->
		<a class="navbar-brand" href="#">Sidebar navigation</a>

		<!-- sidebar toggle -->
		<button class="navbar-toggler btn btn-link border-0" type="button" id="sidebar" aria-label="Toggle navigation">
			<span class="navbar-toggler-icon"></span>
		</button>
	</nav>
</header>

<!-- sidebar, content -->
<div class="d-flex">

	<!-- sidebar -->
	<nav role="navigation" class="sidebar sidebar--gray-200 rounded-0" id="navigation">

		<!-- sidebar menu -->
		<div class="sidebar__menu">
			<div class="sidebar__menu--fixed"></div>
		</div>
	</nav>

	<!-- content -->
	<main role="main" class="container-fluid"></main>
</div>

<footer class="fixed-bottom text-right pt-3 pr-5 pb-2 d-none d-sm-block">
	<p class="text-muted">
		<a href="https://github.com/accgit" class="text-muted text-decoration-none" title="Author's website">&copy Accgit</a>
	</p>
</footer>
```

