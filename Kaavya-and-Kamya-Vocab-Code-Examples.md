Binary/Hexadecimal, Bit, Nibble, Byte, Lossless/Lossy Compression, **Metadata**
**Computer Network,** Parallel/Distributed computing
Protocol, **TCP/IP, HTTP,** GET, POST
MVC, **CRUD, FETCH**, Async, REST, **API/Library**
**OOP, Class,** Attribute, **Method, Object**
**Procedures/Functions, Data/procedural Abstraction**
**Sort, Search-Linear/Binary,** Blueprints

Hexadecimal: 

Binary:
What is ** binary/bit/byte/nibble**: It is a numbering system in computing that uses a series of** 0 and 1's** which also can be classified as a bit. 0 Is when the bit is off and 1 is when the bit is on. Here is an example from the binary lab in which the lightbulb turns on when we turn on a bit and turns off the bit when we turn off the light bulb. If we use the negative one button on the top it turns on all the bits. There is 8 **bits** in a **byte** and there are four bits in a ** nibble**

Here is a table describing bit/nibble/byte
it uses base 2 in order to calculate the binary numbers into decimal values
| Length  | Example |
| ------------- | ------------- |
| Bit 1  | 0/1 |
| Nibble 4 | 1011=11 |
| Byte 8  | 11111111=256 |
```
 // add is positive integer, subtract is negative integer turning on and off a bit turning on 8 bits would be a byte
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
```
hex = parseInt(binary, 2).toString(16);
        document.getElementById('hexadecimal').innerHTML = hex;
```
Lossless Compression: Is essentially when the file size gets compressed but the integrity of the file does not get impacted. An example of this is within the RGB lab in which we manipulated the image data to save space. Another example is when we download files when we download files in a zip it is compresses the data. 

Lossy Compression: