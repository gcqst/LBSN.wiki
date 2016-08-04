Welcome to the LBSN wiki!
<!DOCTYPE html>
<html ng-app="exampleApp">
<head>
    <title>Directive Scopes</title>
    <script src="angular.js"></script>
    <link href="bootstrap.css" rel="stylesheet" />
    <link href="bootstrap-theme.css" rel="stylesheet" />
    <script type="text/ng-template" id="scopeTemplate">
        <div class="panel-body">
            <p><button type="button" class="btn btn-primary" ng-click="increase();increase2()">Increase</button></p>
        </div>
    </script>
    <script type="text/javascript">
        angular.module("exampleApp", [])
            .directive("scopeDemo", function () {
                return {
                    link:function(scope, element, attrs){
                        scope.initValue = 0;
                        scope.increase = function(){
                            scope.canUse = !scope.canUse;
                            scope.initValue = scope.initValue +1;
                            alert(scope.canUse + "->" + scope.initValue);
                        }
                    },
                    restrict:"E",
                    template: function () {
                        return angular.element(
                            document.querySelector("#scopeTemplate")).html();
                    }
                }
            })
        .controller("scopeCtrl", function ($scope) {
            $scope.canUse = false;
            $scope.increase2 = function(){
                console.log("initValue->"+$scope.initValue);
            };
        });
    </script>
</head>
<body ng-controller="scopeCtrl">
    <div class="panel panel-default">
      
        <div class="panel-body">
            <scope-demo></scope-demo>
        </div>
        <div>
            <p><button type="button" class="btn btn-primary" ng-show="canUse">Show</button></p>
        </div>
    </div>
</body>
</html>
