#### index.html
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
      <button type="button" class="btn btn-success" data-template-url="app/modal/template.html" bs-modal="modal">Create a New Review
      </button>
    </div>
    <!-- Reviews display here -->
    <div class="reviews">
      <h3 ng-show="app.panels.length > 0">Past Reviews</h3>
      <div class="panel-group" ng-model="app.panels.activePanel" role="tablist" aria-multiselectable="true" bs-collapse>
        <div class="panel panel-default" ng-repeat="panel in app.panels">
          <div class="panel-heading" role="tab">
            <h4 class="panel-title" bs-collapse-toggle>
                {{ panel.subject }}
                <span class="glyphicon glyphicon-trash"></span>
            </h4>
          </div>
          <div class="panel-collapse" role="tabpanel" bs-collapse-target>
            <div class="panel-body">
              {{ panel.content }}
            </div>
          </div>
        </div>
      </div>
    </div>
    <!-- END display of reviews
  </section>


  <script src="bower_components/angular/angular.min.js"></script>
  <script src="bower_components/angular-animate/angular-animate.min.js"></script>
  <script src="bower_components/angular-strap/dist/angular-strap.min.js"></script>
  <script src="bower_components/angular-strap/dist/angular-strap.tpl.min.js"></script>
  <script src="app/app.js"></script>
</body>
</html>
```

#### Reviews and Collapse functionality in controller
``` javascript
angular.module('angularStrAPP', ['ngAnimate','mgcrea.ngStrap'])

.controller('MainCtrl', function($modal, $timeout, $alert){
  var self = this;
  this.name = "AngularStrap"

  // Modal Template Demo
  this.reviewIt = function(){
    this.panels.push({
      subject: self.subject,
      content: self.content
    })

    self.subject = "";
    self.content = "";
  }
  // END Modal Template Demo
 
  // Collapse Panels
  // Collection of reviews to start out with
  this.panels = [
    {
      subject: "Excellent Robot",
      content: "The 1x Robot is so useful in so many ways! It can count and sort your change, fix your satellite on the roof, and even clean out the litterbox",
    },
    {
      subject: "So Terrible, And Scary",
      content: "The 1x Robot is scary because hes better at everything than me",
    },
  ];

  // the -1 defaults to making sure all collapses remain closed
  this.panels.activePanel = -1;
  // END Collapse Panels
})
```