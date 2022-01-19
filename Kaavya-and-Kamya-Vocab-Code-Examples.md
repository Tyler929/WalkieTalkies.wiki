Binary/Hexadecimal, Bit, Nibble, Byte, Lossless/Lossy Compression, **Metadata**
**Computer Network,** Parallel/Distributed computing
Protocol, **TCP/IP, HTTP,** GET, POST
MVC, **CRUD, FETCH**, Async, REST, **API/Library**
**OOP, Class,** Attribute, **Method, Object**
**Procedures/Functions, Data/procedural Abstraction**
**Sort, Search-Linear/Binary,** Blueprints

Binary/Hexidecimal 

What is binary: It is a numbering system in computing that uses a series of 0 and 1. 0 Is when the bit is off and 1 is when the bit is on. 

```
 // add is positive integer, subtract is negative integer
    function add(n) {
        let binary = getBits();
        // convert to decimal and do math
        let decimal = parseInt(binary, 2);
        if (n > 0) {  // PLUS
            decimal = MAX === decimal ? 0 : decimal += n; // OVERFLOW or PLUS
        } else  {     // MINUS
            decimal = 0 === decimal ? MAX : decimal += n; // OVERFLOW or MINUS
        }
        // convert the result back to binary
        binary = decimal_2_base(decimal, 2);
        // update conversions
        setConversions(binary);
        // update bits
        for (let i = 0; i < binary.length; i++) {
            let digit = binary.substr(i, 1);
            document.getElementById('digit' + i).value = digit;
            if (digit === "1") {
                document.getElementById('bulb' + i).src = "{{ imgBulbOn }}";
                document.getElementById('butt' + i).innerHTML = "{{ msgTurnOff }}";
            } else {
                document.getElementById('bulb' + i).src = "{{ imgBulbOff }}";
                document.getElementById('butt' + i).innerHTML = "{{ msgTurnOn }}";
            }
        }
    }
```
