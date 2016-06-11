Welcome to the ngGridify wiki!

ngGridify is a quick and easy way to show some data on the page, and be able to sort it, configure the columns and bind some sort of javascript function to a button on each line if you want to.

It's built with AngularJS 1.5.x and Bootstrap (although it's not required) and you can knock some data onto a page in seconds before you can say Bingo.

**Installation**
To install ngGridify, you just need to .........

_npm install ng-gridify_

**Required stuff**
Only three scripts are required, and after you have run 'npm install', just make a reference to the following resources in your HTML document.

    <script src="./node_modules/angular/angular.min.js"></script>
    <script src="./node_modules/ng-gridify/ngGridify.js"></script>
    <link href="/node_modules/bootstrap/dist/css/bootstrap.min.css" rel="stylesheet">

**Using the component**
To use the component itself, you just need to add the reference in your angular module like so.

    angular.module('YourApplication', ['ngGridify'])

Then you can use the component like so.

    <ng-gridify config='config'></ng-gridify>

Notice that the component takes a 'config' object? More about that next

**The Config Object**
The config object contains the data, and any options that you want to apply to the component, such as whether to show paging, how many items appear on a single page, and the columns that are required to be built by the component; including their types.