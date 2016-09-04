### Requirement
- jQuery 
- Raphaël
- Morris

### Bower
```
$ bower install angular-morris-chart --save
```

### Npm
```
$ npm install angular-morris-chart --save
```
### Download 
[minified from master branch](https://raw.githubusercontent.com/st1s/angular-morris-chart/master/src/build/module/angular-morris/angular-morris.min.js)

[full from master branch](https://raw.githubusercontent.com/st1s/angular-morris-chart/master/src/build/module/angular-morris/angular-morris.js)

### CDN 1.3 (new version)
Minified version:
[https://cdnjs.cloudflare.com/ajax/libs/angular-morris/1.3.0/angular-morris.min.js](https://cdnjs.cloudflare.com/ajax/libs/angular-morris/1.3.0/angular-morris.min.js)

Full version:
[https://cdnjs.cloudflare.com/ajax/libs/angular-morris/1.3.0/angular-morris.js](https://cdnjs.cloudflare.com/ajax/libs/angular-morris/1.3.0/angular-morris.js)



### CDN 1.2 (old version)
Minified version:
[https://cdnjs.cloudflare.com/ajax/libs/angular-morris-chart/1.2.0/angular-morris-chart.min.js](https://cdnjs.cloudflare.com/ajax/libs/angular-morris-chart/1.2.0/angular-morris-chart.min.js)

Full version:
[https://cdnjs.cloudflare.com/ajax/libs/angular-morris-chart/1.2.0/angular-morris-chart.js](https://cdnjs.cloudflare.com/ajax/libs/angular-morris-chart/1.2.0/angular-morris-chart.js)


## Add morris and it dependencies to your page

```
<script src="//ajax.googleapis.com/ajax/libs/jquery/1.9.0/jquery.min.js"></script>
<script src="//cdnjs.cloudflare.com/ajax/libs/raphael/2.1.0/raphael-min.js"></script>
<script src="//cdnjs.cloudflare.com/ajax/libs/morris.js/0.5.1/morris.min.js"></script>
```

## Add our module
```
<script src="//cdnjs.cloudflare.com/ajax/libs/angular-morris/1.3.0/angular-morris.min.js"></script>
```

## Inject dependency
Make sure you injected `angular.morris` into your angular project

```js
angular.module('my.app', [
    'angular.morris'
])
```