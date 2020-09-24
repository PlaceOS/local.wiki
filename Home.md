### Useful database manipulation

Remove an item from an array

```javascript
r.db('place_development').table('sys').update({
  zones: r.row('zones').difference(['zone-Epa~Jlq-l0'])
})
```



