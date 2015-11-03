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
    <button class="btn hamburger" data-template-url="app/aside/aside.html" data-placement="left" data-animation="am-slide-left" bs-aside="aside" data-container="body"><i class="glyphicon glyphicon-menu-hamburger"></i></button>
  </header>

  <section class="mainContent container-fluid">
    <div class="creation">
      <img src="https://gbatemp.net/data/avatars/l/353/353855.jpg?1410417526" alt="">
      <button type="button" class="btn btn-success" data-template-url="app/modal/template.html" bs-modal="modal">Create a New Review
      </button>
    </div>

    <div class="reviews">
      <h3 ng-show="app.panels.length > 0">Past Reviews</h3>
      <div class="panel-group" ng-model="app.panels.activePanel" role="tablist" aria-multiselectable="true" bs-collapse>
         <!-- track by $index gives us a nice and easy way to grab each review and delete it individually -->
        <div class="panel panel-default" ng-repeat="panel in app.panels track by $index">
          <div class="panel-heading" role="tab">
            <h4 class="panel-title" bs-collapse-toggle>
                {{ panel.subject }}
                <!-- here we will call our delete function and pass it the $index of this review -->
                <span class="glyphicon glyphicon-trash" ng-click="app.deleteReview($index)"></span>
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
  </section>


  <script src="bower_components/angular/angular.min.js"></script>
  <script src="bower_components/angular-animate/angular-animate.min.js"></script>
  <script src="bower_components/angular-strap/dist/angular-strap.min.js"></script>
  <script src="bower_components/angular-strap/dist/angular-strap.tpl.min.js"></script>
  <script src="app/app.js"></script>
</body>
</html>
```

#### Delete functionality and alert in controller
``` javascript
angular.module('angularStrAPP', ['ngAnimate','mgcrea.ngStrap'])

.controller('MainCtrl', function($modal, $alert){
  var self = this;
  this.name = "AngularStrap"

  // Modal Demo
  this.modal = $modal({title: 'Hello', content: 'Whats Up?!', show: false});

  this.showModal = function() {
    self.modal.show()
  };
  // END Modal Demo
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

  this.panels.activePanel = -1;

  // Alert Demo
  // here using the $alert service we can construct a simple alert
  this.myAlert = $alert({title: 'Woah!', content: 'A review has been deleted!', placement: 'top-right', type: 'danger', show: false, duration: 2});
  // END Alert Demo
  
  // delete function with the $index passed in
  this.deleteReview = function(index){

    // Here we go to our review array and remove that index from it
    this.panels.splice(index, 1);

    // We then alert the user that a review has been deleted with the alert we created earlier
    self.myAlert.$promise.then(function() {self.myAlert.show()});

  }
  // END Collapse Panels
})
```