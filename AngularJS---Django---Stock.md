## Django ##
### 教程 ###
http://www.runoob.com/django/django-tutorial.html

### 下载 ###
> pip install Django

### 初始化工程 ###
> django-admin.py startproject stockweb

### 启动工程 ###
python manage.py runserver

### 引用js路径 ###
参考：
http://www.cnblogs.com/wang_yb/archive/2011/04/21/2024311.html

## AngularJS ##
### 教程 ###
http://www.runoob.com/angularjs/angularjs-tutorial.html

### 典型例子 ###
````javascript
<!DOCTYPE html>
<html>
<script src="http://apps.bdimg.com/libs/angular.js/1.3.9/angular.min.js"></script>
<body>

<div ng-app="myApp" ng-controller="personCtrl">

名: <input type="text" ng-model="firstName"><br>
姓: <input type="text" ng-model="lastName"><br>
<br>
姓名: {{fullName()}}

</div>

<script>
var app = angular.module('myApp', []);
app.controller('personCtrl', function($scope) {
    $scope.firstName = "John";
    $scope.lastName = "Doe";
    $scope.fullName = function() {
        return $scope.firstName + " " + $scope.lastName;
    }
});
</script>

</body>
</html>
````

## angularJSAndDjango ##
### 示例参考 ###
angularJS和Django融合在一起的示例：

http://www.cnblogs.com/lanye/p/3591089.html
