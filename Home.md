# Some admin commands

## Integrity checks

### No missing
```
xquery doc('geokrety')//geokret[@missing=""]
xquery count(doc('geokrety')//geokret[@missing=""])
```

### No ownername
```
xquery doc('geokrety')//geokret[not(@ownername)]
xquery count(doc('geokrety')//geokret[not(@ownername)])
```

## Repairs

### Reprocess errors
```
xquery for $i in doc('pending-geokrety')/gkxml/errors/geokret return (insert node $i as last into doc('pending-geokrety')/gkxml/geokrety, delete node $i)
```
