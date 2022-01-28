## Vocab

Binary: A series of two numbers; 1's and 0's, 1 represents on and 0 represents off.

HexaDecimal: A system of numbers from 0-9 and Letters A-F, representing data.

Byte: Contains 8 bits

Bit: cells of data made up of binary

Nibble: Contains 4 bits (half a byte)

![](https://bekimdauti.files.wordpress.com/2019/10/binary-system.jpg)

```
hex = parseInt(binary, 2).toString(16);
        document.getElementById('hexadecimal').innerHTML = hex;
```
| Length  | Example |
| ------------- | ------------- |
| Bit 1  | 0/1 |
| Nibble 4 | 1011=11 |
| Byte 8  | 11111111=256 |

Ex: 10011101101010110

Example of binary elements in code: (From Binary Lab)


        function getBits() {
            let bits = "";
            for(let i = 0; i < BITS; i++) {
                bits = bits + document.getElementById('digit' + i).value;
            }
            return bits;
        }

        function getBits1() {
            let bits = "";
            for(let i = 0; i < BITS; i++) {
                bits = bits + document.getElementById('sumdigit' + i).value;
            }
            return bits;
        }

        // setter for DOM values
        function setConversions(binary) {
            document.getElementById('binary').innerHTML = binary;
            let signBits = binary.substr(0, 1);
            let binaryValue = binary.substr(1, binary.length - 1);
            // DOM assignment to Octal conversion
            document.getElementById('octal').innerHTML = parseInt(binaryValue, 2).toString(8);
            // DOM assignment to Hexadecimal conversion
            document.getElementById('hexadecimal').innerHTML = parseInt(binaryValue, 2).toString(16);
            // DOM assignment to Decimal conversion
            if (signBits == 0) {
                document.getElementById('decimal').innerHTML = parseInt(binaryValue, 2).toString(10);
            } else {
                document.getElementById('decimal').innerHTML = (parseInt(binaryValue, 2) - 2 ** (BITS - 1)).toString(10);
            }
             /* Hack: show ASCII printable character(s) for each 8 bits
             DOM assignment by converting decimal https://www.w3schools.com/jsref/jsref_fromcharcode.asp
             below ASCII for more ideas of where to make changes
             */
            // DOM assignment to ASCII conversion
            document.getElementById('ascii').innerHTML = String.fromCharCode(parseInt(binary, 2)).toString(10);
            document.getElementById('unicode').innerHTML = AsciiToUnicode(document.getElementById('ascii').innerHTML);
        }

        function setConversions1(binary) {
            document.getElementById('binary1').innerHTML = binary;
            {#let signBits = document.getElementById('firstsumdigit').value;#}
            let binaryValue = document.getElementById('firstsumdigit').value + binary.substr(0, binary.length);
            // DOM assignment to Octal conversion
            document.getElementById('octal1').innerHTML = parseInt(binaryValue, 2).toString(8);
            // DOM assignment to Hexadecimal conversion
            document.getElementById('hexadecimal1').innerHTML = parseInt(binaryValue, 2).toString(16);
            // DOM assignment to Decimal conversion
            document.getElementById('decimal1').innerHTML = parseInt(binaryValue, 2).toString(10);
            {#if (signBits == 0) {#}
            {#    document.getElementById('decimal1').innerHTML = parseInt(binaryValue, 2).toString(10);#}
            {# else {#}
            {#    document.getElementById('decimal1').innerHTML = (parseInt(binaryValue, 2) - 2 ** (BITS)).toString(10);#}
            {# }#}
            /* Hack: show ASCII printable character(s) for each 8 bits
            DOM assignment by converting decimal https://www.w3schools.com/jsref/jsref_fromcharcode.asp
            below ASCII for more ideas of where to make changes
            */
            // DOM assignment to ASCII conversion
            document.getElementById('ascii1').innerHTML = String.fromCharCode(parseInt(binary, 2)).toString(10);
            document.getElementById('unicode1').innerHTML = AsciiToUnicode(document.getElementById('ascii1').innerHTML);
        }

Data abstraction/Objects: A process of hiding unwanted or irrelevant details from the end-user. Objects are a type of data abstraction as they may be anything containing data, functions, variables, or methods.

Lossless Compression: Compressing data (the file) without losing data

ex: downloaded files off the internet

Lossy Compression: Compressing data (the file) by deleting data within the data 

ex: 
```
from PIL import Image
im = Image.open('x.jpg')
im.save('x.jpg',"JPEG", quality=70)
```

Metadata: Data that provides information about other data BUT doesn't contain the actual information.



Computer Network: PUSD, A system of interconnected computing devices that can exchange data and share resources with each other using protocols - also distributing computing 

Parallel computing: A computer technique capable of processing several computer processes simontainiusly. 

TCP/IP: Both TPC (Transmission Control Protocol) and IP (Internet Protocol) are protocols that allow computers to communicate --> IP is an address you input, deployment manager uses it, using the ip address, they communicate data across computing devices (Raspberry pi). The IP is responsible for obtaining the data while the TCP is responsible for carrying-out or delivering the data.

HTTP: A type of protocol standing for Hypertext Transfer Protocol, we use http code for our projects. It can communicate between web browsers and web servers.

GET: Asks the server to retrieve a type of data.

POST: Submits and processes the data into the server.

Request/Response: Requests information/data from a server then is given a response from the server, similar to GET and POST with the difference being

![](file:///Users/tylerhickman/Desktop/Screen%20Shot%202022-01-28%20at%2011.40.21%20AM.png)


![](https://images.tutorialedge.net/uploads/rest-api.png)

Ex:
```
@app.route('/aboutTyler/', methods=['GET', 'POST'])
def aboutTyler():
    # submit button has been pushed
    if request.form:
        name = request.form.get("name")
        if len(name) != 0:  # input field has content
            return render_template("aboutTyler.html", name=name)
    # starting and empty input default
    return render_template("aboutTyler.html", name="World")
```
Library: Libraries are compilations of all sorts of data including processes, programs, functions, and many more. An example of a library we use may be SQL.

Dependencies: A dependency in code would be a missing library or function which the code depends on to run correctly, "Module not found" is an  example of a dependency.

Import: Importing allows reference to external codes or functions, one can import anything such as modules, web frameworks (ex: flask). When creating an Api, one must import the requests module which sends HTTP requests using Python. 
```
from flask import Blueprint, render_template, request, url_for, redirect, jsonify, make_response
```
Web API: Standing for Application Program Interface, a web API uses HTTP and is similar to a library in the sense it stores data, although it is different as it needs a connection to function.

REST: Is used in HTTP and JSON to GET, POST, and DELETE; changes the DOM when expressing the JSON.

FETCH: Used in SQL (Structured Query Language) and retrieves sections of data, basically, it grabs file and downloads them into your repository.

Async: A type of parallel processing allowing the user to jump between tasks and procedures. 

Blueprints: Allows the program to go through data more efficiently, almost compressing the application. 

Ex: 
```
blueprint defaults https://flask.palletsprojects.com/en/2.0.x/api/#blueprint-objects
app_crud = Blueprint('crud', __name__,
                     url_prefix='/crud',
                     template_folder='templates/crud/',
                     static_folder='static',
                     static_url_path='assets')
```
MVC: Stands for the Model view controller and manipulates the logic 3 ways within the program - Model, View, Control. Although Flask is a framework, it uses python instead of MVC.

```
From the top of main.py:
from flask import Flask, render_template, request
from __init__ import app
import requests
from image import image_data
from crud.app_crud import app_crud
from pathlib import Path
```

Code Sequence: Code sequences may be defined as many things, although they are executed with a specific order. Code sequences can look like many things in python, java, html, exc... 

Procedures/Functions: A procedure is a block of code that is called to complete a task, procedures also look like many things but one can be described as: 16 is put into sqr, we don't know what sqr is, but we know it square roots the 16 into 4.

Procedural Abstraction: When we write code blocks or sections containing code and utilize it.

Example of procedure:

![](https://www.cse.wustl.edu/~cytron/101Pages/f08/Notes/Procedures/sqrt-proc.gif)

![](https://www.theschoolrun.com/sites/theschoolrun.com/files/u9/procedures_repeated_code.png)


OOP: Standing for (Object-Oriented Programming), OOP is basically a program model which organizes software design around data, relys 

Class: You would write a class when creating an OOP language, its data and functions.

Attribute: A piece of information determining the properties of a field or tag in a database or a string of characters in a display.


Method: A method is a procedure in OOP that is related to a message and an object. It is part of a class and includes any object of that class.

CRUD: CRUD means to create, read, update and delete. It identify the major python functions related to the database.

```
# CRUD update: updates users name, password, phone
    # returns self
    def update(self, name, password="", phone=""):
        """only updates values with length"""
        if len(name) > 0:
            self.name = name
        if len(password) > 0:
            self.password = password
        if len(phone) > 0:
            self.phone = phone
        db.session.commit()
        return self

    # CRUD delete: remove self
    # None
    def delete(self):
        db.session.delete(self)
        db.session.commit()
        return None
```

Sort: Sorting is an algorithm that puts lists in a specific order.
#declaring a list of students
```
student = ['Tyler','Katie','Mortensen','Naidu','Joseph','Albert','Cameron']
print("The original list is: ")
print(student)
#sorting the list
#using the sort() function
student.sort()
print("The sorted list is: ")
print(student)
```

Search-Linear/Binary: Search binary identifies the list of middle numbers then splits it into two bounds. Then, it rotates through the list until the wanted number is found.

