# Hints for creating an Angular application

In this tutorial you will create an Angular application that will implement a "comment" application.  You will allow the users to create posts and then comment on other people's posts. Much of this tutorial is taken from <a href="https://thinkster.io/mean-stack-tutorial/">this Flapper News</a> site and you may want to look at it if you get stuck.

The following steps may help you in becoming familiar with Angular.

Lets get started with the following view "index.html" that will give us a basic app.</li>

```html
  <html>
  <head>
    <title>News</title>
    <script src="//ajax.googleapis.com/ajax/libs/angularjs/1.2.19/angular.min.js"></script>
    <script src="app.js"></script>
  </head>
  <body ng-app="News" ng-controller="MainCtrl">
    <div>
      {{test}}
    </div>
  </body>
  </html>
```

Now create the controller "app.js".

```javascript
  angular.module('News', [])
    .controller('MainCtrl', [
    '$scope',
    function($scope){
      $scope.test = 'Hello world!';
    }
    ]);
```

You now have your hello world Angular app.
 Now we are going to modify the controller to include some new model data with posts.

```javascript
  $scope.posts = [
    'Post 1',
    'Post 2',
    'Post 3',
    'Post 4',
    'Post 5'
  ];
```

And add some Angular code to display the posts.

```html
  <div ng-repeat="post in posts">
  {{post}}
  </div>
```

 Now lets add upvotes to our posts and make each array element an object.

```javascript
  $scope.posts = [
    {title:'Post 1', upvotes:5},
    {title:'Post 2', upvotes:6},
    {title:'Post 3', upvotes:1},
    {title:'Post 4', upvotes:4},
    {title:'Post 5', upvotes:3}
  ];
```

And change the view to show upvotes.

```html
  <div ng-repeat="post in posts">
  {{post.title}} - upvotes: {{post.upvotes}}
  </div>
```

 Of course, you want to sort the posts based on popularity, so include a <a href="https://code.angularjs.org/1.2.19/docs/api/ng/filter">filter</a>.

```html
  <div ng-repeat="post in posts | orderBy: '-upvotes'">
  {{post.title}} - upvotes: {{post.upvotes}}
  </div>
```

 Now that we have the list displayed, it would be nice to add posts to the list.  First create a controller function that will add an object to the posts array.

```javascript
  $scope.addPost = function() {
    $scope.posts.push({title:'A new post',upvotes:0});
  };
```
Then add a button to call the function in your html file.

```html
  <button ng-click="addPost()">Post</button>
```

Make sure everything is working.  You should see the new post in your list.
 Now we want to allow the user to enter custom post data.  So create a <a href="https://docs.angularjs.org/guide/forms">form</a>.

```html
  <form ng-submit="addPost()">
    <input type="text" ng-model="formContent"></input>
    <button type="submit">Post</button>
  </form>
```

And modify the controller to get the data from the model.  The controller will also clear the form.

```javascript
  $scope.addPost = function() {
    $scope.posts.push({title:$scope.formContent,upvotes:0});
    $scope.formContent='';
  };
```

 Now that we have the ability to add posts, we ought to allow the user to upvote the posts he likes.  Next to each post, we will place a click-able character that the user can select to increment the upvotes.  Notice that the parameter to incrementUpvotes is passed by reference so the list is automatically rearranged.
<p>
First, modify the html to have the clickable character

```html
  <div ng-repeat="post in posts | orderBy: '-upvotes'">
    <span ng-click="incrementUpvotes(post)">^</span>
    {{post.title}} - upvotes: {{post.upvotes}}
  </div>
```

Then add the function to the controller app.js

```javascript
  $scope.incrementUpvotes = function(post) {
    post.upvotes += 1;
  };
```

The click in the view called the controller which changed the model which then updated the order in the view.
 Now lets make things look a little better.  Use the bootstrap css to spruce things up.

```html
  <html>
  <head>
    <title>News</title>
    <link href="//maxcdn.bootstrapcdn.com/bootstrap/3.2.0/css/bootstrap.min.css" rel="stylesheet">
    <script src="//ajax.googleapis.com/ajax/libs/angularjs/1.2.19/angular.min.js"></script>
    <script src="app.js"></script>

  </head>
  <body ng-app="News" ng-controller="MainCtrl">
  <div class="row">
  <div class="col-md-6 col-md-offset-3">
  <div class="page-header"> 
    <h1>News</h1>
  </div>

    <form ng-submit="addPost()" style = "margin-top30px;">
      <input type="text" ng-model="formContent"></input>
      <button type="submit">Post</button>
    </form>
    <div>
      {{test}}
    </div>
    <div ng-repeat="post in posts | orderBy: '-upvotes'">
      <span class="glyphicon glyphicon-thumbs-up" ng-click="incrementUpvotes(post)"></span>
      {{post.title}} - upvotes: {{post.upvotes}}
    </div>
  </div>
  </div>
  </body>
  </html>
```

 So far, we have been storing the post data directly in the controller.  Although this may work for some application, it has some disadvantages:
<ul>
 When the controller goes out of scope, you lose the data.
 The data is difficult to access from other controllers.
 The data is difficult to mock up for automated tests.
</ul>
To solve this problem, lets create a <a href="https://docs.angularjs.org/guide/services">service</a> inside of the app.js file.  Services and factories are declared in much the same way that controllers are declared.
<p>
Create a factory for posts in "app.js".

```javascript
  angular.module('News', [])
  .factory('postFactory', [function(){
    var o = {
      posts: []
    };
    return o;
  }])
```

The factory contains an array of posts that will be visible to any angular module that cares to inject it. 
 Now inject the service into MainCtrl.

```javascript
  .controller('MainCtrl', [
    '$scope',
    'postFactory',
    function($scope, postFactory){
      $scope.posts = postFactory.posts;
```

Since we can only have two way data binding with $scope variables, we will set a scope variable in the controller to mirror the array returned from the service.
 Now we need to talk about routing in Angular.  This will also give us the oportuntity to talk about external extensions to Angular.
<p>
The <a href="https://github.com/angular-ui/ui-router">AngularUI Router</a> is a routing framework for AngularJS, which allows you to organize the parts of your interface into a state machine. Unlike the <a href="https://docs.angularjs.org/api/ngRoute/service/$route">$route service</a> in the Angular ngRoute module, which is organized around URL routes, UI-Router is organized around <a href="https://github.com/angular-ui/ui-router/wiki">states</a>, which may optionally have routes, as well as other behavior, attached.
<p> First include the library after you include Angular in your html file.

```html
  <script src="//cdnjs.cloudflare.com/ajax/libs/angular-ui-router/0.2.10/angular-ui-router.js"></script>
```

And modify your app.js script to include the router.

```javascript
  angular.module('News', ['ui.router'])
```

 Now add a new state for your router in your app.js, using the Angular config() function.  Add it right after the .factory.

```javascript
  .config([
    '$stateProvider',
    '$urlRouterProvider',
    function($stateProvider, $urlRouterProvider) {
      $stateProvider
        .state('home', {
          url: '/home',
          templateUrl: '/home.html',
          controller: 'MainCtrl'
        });
      $urlRouterProvider.otherwise('home');
  }])
```

This config sets up a home route that should be controlled by MainCtrl.  We will then add an inline home template around our existing content in the body.

```html
  <script type="text/ng-template" id="/home.html">
    <div class="page-header">
      <h1>News</h1>
    </div>
    <!-- rest of existing code for the page -->
  </script>
```

Using this syntax, we can create multiple routes inside of a single page application.  We just need to tell ui-router where to place the template of the active state with a ui-view tag.  Modify the body tag to provide the ui-view placement.

```html
  <body ng-app="News">
    <div class="row">
      <div class="col-md-6 col-md-offset-3">
        <ui-view></ui-view>
      </div>
    </div>
```

When the "home.html" route is selected, the ui-view body will be populated with the "home.html" template.
 Now lets add a route that will allow us to display comments that users make about the posts.  This route will also let us create new comments about a post.  First create a new state.  Notice that we will pass this state the 'id' of the post that the comments are connected to.

```javascript
  .state('posts', {
    url: '/posts/{id}',
    templateUrl: '/posts.html',
    controller: 'PostCtrl'
  });
```

Then fill in the PostCtrl

```javascript
  .controller('PostCtrl', [
    '$scope',
    '$stateParams',
    'postFactory', 
    function($scope, $stateParams, postFactory){
      $scope.post = postFactory.posts[$stateParams.id];
      $scope.addComment = function(){
        if($scope.body === '') { return; }
        $scope.post.comments.push({
          body: $scope.body,
          upvotes: 0
        });
        $scope.body = '';
      };
    $scope.incrementUpvotes = function(comment){
      comment.upvotes += 1; 
    };
  }]);
```

Notice that a different incrementUpvotes function is called for this route.  Now add an anchor to the view beside each post that will allow us to go to the 'posts' route.

```html
  <div ng-repeat="post in posts | orderBy: '-upvotes'">
    <span class="glyphicon glyphicon-thumbs-up" ng-click="incrementUpvotes(post)"></span>
    {{post.title}} - upvotes: {{post.upvotes}}
    <a href="#/posts/{{posts.indexOf(post)}}">Comments</a>
  </div>
```

We could have used
```html
  <a href="#/posts/{{$index}}">Comments</a>
```

for the anchor, but it would have taken us to the wrong entry because our items have been sorted by upvotes.  By getting the index of the post in the array of posts, we can identify the correct post.  Experiment with the URLs to make sure you understand how the route for posts works.  "posts/0" should get you to the first post.
<p>
Now add the html for the route

```html
  <script type="text/ng-template" id="/posts.html">
    <div class="page-header">
      <h3>
          {{post.title}}
      </h3>
    </div>

    <div ng-repeat="comment in post.comments | orderBy:'-upvotes'">
      <span class="glyphicon glyphicon-thumbs-up"
        ng-click="incrementUpvotes(comment)"></span>
      {{comment.upvotes}}
      <span style="font-size:20px; margin-left:10px;">
        {{comment.body}}
      </span>
    </div>
    <form ng-submit="addComment()"
      style="margin-top:30px;">
      <h3>Add a new comment</h3>

      <div class="form-group">
        <input type="text"
        class="form-control"
        placeholder="Comment"
        ng-model="body"></input>
      </div>
      <button type="submit" class="btn btn-primary">Post</button>
    </form>

  </script>
```

Notice that this view uses the $scope.post variable that was set in the controller.
 The only thing we need to do now is to add the comments array to a post when we create it inside of MainCtrl.

```javascript
  $scope.addPost = function(){
      if($scope.formContent === '') { return; }
      $scope.posts.push({
        title: $scope.formContent,
        upvotes: 0,
        comments: []
      });
      $scope.title = '';
    };
```

If you are stuck, you might want to refer to my working front end <a href="http://bioresearch.byu.edu/cs260/angularComplexWorks.html">index.html</a> and <a href="http://bioresearch.byu.edu/cs260/angularComplexWorksAppJS.html">app.js</a>
