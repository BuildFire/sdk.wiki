To utilize our transitions you must include 
`<link rel="stylesheet" href="../../../styles/page-transition.css">` and 
`<script src="../../../scripts/angular/angular-animate.min.js"></script>` 
into your app file. 

You will need to load the ngAnimate module in your application by adding it as a dependent module:
`angular.module('app', ['ngAnimate']);`

Then on include the class name slide on your ng-view `<div class="slide" ng-view></div>`