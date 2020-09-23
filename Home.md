### Useful database manipulation

Remove an item from an array

```javascript
r.db('place_development').table('sys').replace(function(sys) {
  var zones = sys['zones'];
  var pos = zones.indexOf('Banana');
  zones.splice(pos, 1);
  return sys.merge({'zones': zones});
});
```



