Full information about directives in [Oficial Angular Documentation](https://docs.angularjs.org/guide/directive)

```html
<directive></directive>
<div directive></div>
<div directive="data"></div>
```

```javascript
.directive('directive', function() {
  return {
    templateUrl: 'my-customer.html'
  };
});
```
Directives also accept attributes, who can change templates, or internal properties.
```javascript
directive('event', function() {
  return {
    templateUrl: function(elem, attr) {
      return 'event-' + attr.type + '.html';
    }
  };
});
```
```html
<event type="comment"></event>
```

**Restrictions**
We can restrict the directive type, just by adding a property. The restrict option is typically set to:

'A' - only matches attribute name
'E' - only matches element name
'C' - only matches class name
'M' - only matches comment
These restrictions can all be combined as needed:

'AEC' - matches either attribute or element or class name

```
directive('myCustomer', function() {
  return {
    restrict: 'E',
    templateUrl: 'my-customer.html'
  };
});
```

--------------------

When using scope to link attributes, if using syntax "=attr", you are creating a js binding between directive scope and original element. To create just a string (passig only the value), use the syntax "@attr" instead [more info](https://stackoverflow.com/questions/21001198/angularjs-directive-passing-string)

```javascript
return {
    restrict: 'AE',
    scope: {
       max: '@max',
       progress: '@progress',
       error: '@error'
    }
}
```

## Link

```javascript
angular.module('app').directive('miDirectiva', function(miServicio) {

	return {
	    restrict: 'AE',
	    scope: {
	       max: '@max',
	       progress: '@progress',
	       error: '@error'
	    },
	    link: function(scope, elem, attrs) {
	    	// 
	    }
	}

});
```

### Link, pre-link and post-link
```javascript
angular.module('app').directive('miDirectiva', function(miServicio) {

	return {
	    restrict: 'AE',
	    scope: {
	       max: '@max',
	       progress: '@progress',
	       error: '@error'
	    },
	    // link: function(scope, elem, attrs) {
	    // 	//
	    // }
	    link: {
	    	pre: function(scope, elem, attrs) {
	    		//
	    		scope.miServicio = miServicio;
	    	},

	    	link: function(scope, elem, attrs) {
	    		//
	    		scope.miServicio.prepare();
	    	},

	    	post: function(scope, elem, attrs) {
	    		//
	    	}
	    }
	}

});
```