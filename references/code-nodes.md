# Code Nodes

## JavaScript

### Input Access
```javascript
const items = $input.all();
const first = $input.first().json;
```

### Accessing Other Nodes
```javascript
const data = $('Node Name').first().json;
```

### Return Format
**MUST be array with json key**
```javascript
return [{ json: { result: 'value' } }];
```

## Python

### Input Access
```python
items = _input.all()
first = _input.first().json
```

### Return Format
**MUST be list**
```python
return [{"json": {"result": "value"}}]
```
