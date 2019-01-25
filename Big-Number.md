NoobJS BigNumber is an arbitrary-precision base 10,000,000 floating point number implementation.

```javascript
var { BigNumber } = noobjs;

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
| `a.subtract(b)` | Return a - b |
| `a.divide(b)` | Returns a / b (not yet implemented |

### Examples
Calculate factorial

```javascript
let a = new BigNumber('1');
for(let i = 2; i <= 30; i++) {
   a = a.multiply(i);
}

console.log(a.toString());
// 265252859812191058636308480000000
```

----
**Notes**
- [Art of Computer Programming, Volume 2: Seminumerical Algorithms](https://www.amazon.com/Art-Computer-Programming-Seminumerical-Algorithms/dp/0201896842)
- [Yaffle Big Integer Implementation](https://github.com/Yaffle/BigInteger) - Small and fast implementation of Big Integer in Javascript