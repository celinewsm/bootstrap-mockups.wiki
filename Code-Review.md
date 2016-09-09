Very good first attempt of using the bootstrap template for the first time. It is basically a simple idea of following the templates that bootstrap provides us which is really useful as you would have found out. Your replica is very well done! Particularly,

- Arrangement of the navigation bar without using the grid system. The grid system should not be used for the nav-bar.
- Overriding some of the bootstrap classes to include your own css.
- Learning how to use carousel, and getting familiar with the grid system.
- Making the page responsive using the bootstrap grid columns.

Here are some points to note:

- The most important one of them all is the bootstrap grid system. There is a particular way to nest `container`, `column`, and `row`. Read the link to understand it better: [Bootstrap Grid and why it works](http://www.helloerik.com/the-subtle-magic-behind-why-the-bootstrap-3-grid-works). This is not the way it should be nested.

```
<div class="container-fluid">
     <div class="row">
          <div class="container-fluid">
```

- Regarding the same section of code, you should also note down the context in which you should use `container` and `container-fluid`. See the following link here: [Fixed vs Fluid Layout](http://www.codescratcher.com/bootstrap/fixed-and-fluid-layout-in-bootstrap/)

- DO NOT use inline style css, it's NEVER a good thing.

```
<nav class="navbar" role="navigation" style="margin-bottom: 0;">
      <div class="container">
```

- Instead of doing the following to offset bootstrap columns,

```
...
<div class="col-md-5">
</div>
<div class="col-md-2"> 
     <ol class="carousel-indicators">
         <li data-target="#myCarousel" data-slide-to="0" class="active first"></li>
         <li data-target="#myCarousel" data-slide-to="1" class="second"></li>
```
you can use `column offset` which removes the first `col-md-5`:

```
<div class="col-md-2 col-md-offset-5"> 
     <ol class="carousel-indicators">
         <li data-target="#myCarousel" data-slide-to="0" class="active first"></li>
         <li data-target="#myCarousel" data-slide-to="1" class="second"></li>

```

- Your css file has a `double-qoute` at the end of this class which makes page work properly. If the code is not necessary, remove it! Never submit unnecessary code unless you have further plans to improve on it. 
```
.background-div {
  height:480px;
  background: url(img/div-bg.jpg) no-repeat 60% center ;" <<-- double-qoute here
}
```
