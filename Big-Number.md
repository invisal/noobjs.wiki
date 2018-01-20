NoobJS BigNumber is an arbitrary-precision base 10,000,000 floating point number implementation.

```javascript
var { BigNumber } = require('noobjs').Numbers;

var a = new BigNumber('23215463462232348954643.2313543657324234');
var b = new BigNumber('998634346.47722354457887845');

var c = a.add(b);
// 23215463462233347588989.70857791031130185
```

### Methods
| Method | Description |
|----|----|
| `a.add(b)` | Returns a + b. |
| `a.multiply(b)` | Returns a * b (not yet implemented)  |
| `a.subtract(b)` | Return a - b (not yet implemented) |
| `a.divide(b)` | Returns a / b (not yet implemented |