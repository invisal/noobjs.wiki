NoobJS BigNumber is an arbitrary-precision base 10,000,000 floating point number implementation.

```javascript
var { BigNumber } = require('noobjs').Numbers;

var a = new BigNumber('23215463462232348954643.2313543657324234');
var b = new BigNumber('998634346.47722354457887845');
var c = a.add(b);
// 23215463462233347588989.70857791031130185

a = new BigNumber('29321341108209728304299.3435464');
b = new BigNumber('92909728304299.213469');
c = a.multiply(b);
// 2724237835881445460790830381167056711.5025411064616
```

### Methods
| Method | Description |
|----|----|
| `a.add(b)` | Returns a + b. |
| `a.multiply(b)` | Returns a * b |
| `a.subtract(b)` | Return a - b (not yet implemented) |
| `a.divide(b)` | Returns a / b (not yet implemented |