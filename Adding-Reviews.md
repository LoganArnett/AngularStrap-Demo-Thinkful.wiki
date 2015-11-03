#### index.html for adding reviews

``` html
<!DOCTYPE html>
<html lang="en" ng-app="angularStrAPP">
<head>
  <meta charset="UTF-8">
  <title>AngularStrap</title>
  <link rel="stylesheet" href="bower_components/bootstrap/dist/css/bootstrap.min.css">
  <!-- AngularStraps custom css -->
  <link rel="stylesheet" href="http://mgcrea.github.io/angular-strap/styles/libs.min.css">
  <link rel="stylesheet" href="http://mgcrea.github.io/angular-strap/styles/docs.min.css">
  <!-- END AngularStrap custom css -->
  <link rel="stylesheet" href="css/styles.css">
</head>
<body ng-controller="MainCtrl as app">

  <header class="jumbotron">
    <h1>Submit Your Review of the new Robot 1x</h1>
  </header>

  <section class="mainContent container-fluid">
    <div class="creation">
      <img src="https://gbatemp.net/data/avatars/l/353/353855.jpg?1410417526" alt="">
     <!-- this is where we call our modal, using the data-template-url to call to the template we created -->
      <button type="button" class="btn btn-success" data-template-url="app/modal/template.html" bs-modal="modal">Create a New Review
      </button>
     <!-- END modal button -->
    </div>
  </section>


  <script src="bower_components/angular/angular.min.js"></script>
  <script src="bower_components/angular-animate/angular-animate.min.js"></script>
  <script src="bower_components/angular-strap/dist/angular-strap.min.js"></script>
  <script src="bower_components/angular-strap/dist/angular-strap.tpl.min.js"></script>
  <script src="app/app.js"></script>
</body>
</html>
```

#### Modal Template: app/modal/template.html(Uses the MainCtrl as app also)
``` html
<div class="modal" tabindex="-1" role="dialog" aria-hidden="true">
  <div class="modal-dialog">
    <div class="modal-content">
      <div class="modal-header">
        <button type="button" class="close" aria-label="Close" ng-click="$hide()"><span aria-hidden="true">&times;</span></button>
        <h4 class="modal-title">Review of Robot 1x</h4>
      </div>
      <div class="modal-body">
        <form ng-submit="app.reviewIt()" novalidate name="review_form">
          <div class="row">
            <label>Subject:</label><br>
            <input type="text" placeholder="Subject" ng-model="app.subject">
          </div>
          <div class="row">
            <label>Content:</label><br>
            <textarea placeholder="Content" ng-model="app.content"></textarea>
          </div>
          <button class="btn btn-primary" type="submit">Submit</button>
        </form>
      </div>
      <div class="modal-footer">
        <button type="button" class="btn btn-default" ng-click="$hide()">Close</button>
      </div>
    </div>
  </div>
</div>
```

#### Modal Functionality in controller
``` javascript
angular.module('angularStrAPP', ['ngAnimate','mgcrea.ngStrap'])

.controller('MainCtrl', function($modal, $timeout, $alert){
  var self = this;
  this.name = "AngularStrap"

  // Modal Demo
  this.modal = $modal({title: 'Hello', content: 'Whats Up?!', show: false});

  this.showModal = function() {
    self.modal.show()
  };
  // This is just a very generic modal that we can show programmatically with our showModal function
  // END Modal Demo

  // Modal Template Demo
  // Our empty array for now of reviews
     this.panels = [];

  // we call this function in our template in order to add reviews to our Array when we submit the form
  this.reviewIt = function(){
    this.panels.push({
      subject: self.subject,
      content: self.content
    })

    self.subject = "";
    self.content = "";
  }  
  // END Modal Template Demo 
})
```
