Binary/Hexadecimal, Bit, Nibble, Byte, Lossless/Lossy Compression, **Metadata**
**Computer Network,** Parallel/Distributed computing
Protocol, **TCP/IP, HTTP,** GET, POST
MVC, **CRUD, FETCH**, Async, REST, **API/Library**
**OOP, Class,** Attribute, **Method, Object**
**Procedures/Functions, Data/procedural Abstraction**
**Sort, Search-Linear/Binary,** Blueprints

Hexadecimal: Is a base 16 system to further simply the base 2 system presented by the binary.

With this code block we are changing binary which is a base two format and enabling the program to change it into base 16 which represents hexadecimal. Basically converting the argument into a string changing the inner html and representing it through an A-F scale in hexadecimal.  
```
hex = parseInt(binary, 2).toString(16);
        document.getElementById('hexadecimal').innerHTML = hex;
```
Binary:
What is** binary/bit/byte/nibble**: It is a numbering system in computing that uses a series of** 0 and 1's** which also can be classified as a bit. 0 Is when the bit is off and 1 is when the bit is on. Here is an example from the binary lab in which the lightbulb turns on when we turn on a bit and turns off the bit when we turn off the light bulb. If we use the negative one button on the top it turns on all the bits. There is 8 **bits** in a **byte** and there are four bits in a ** nibble**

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

Lossless Compression: Is essentially when the file size gets compressed but the integrity of the file does not get impacted.  Another example is when we download files when we download files in a zip it is compresses the data. 

Lossy Compression: Lossy compression is compressing data in the file by deleting actual things within the file. You are essentially loosing part of the file. In an image that would be taking out pixels within the image to make a less clear image but you can still tell what it is. An example of this is within the RGB lab in which we manipulated the image data to save space.

Sample Pusedo Code
```
from PIL import Image
im = Image.open('x.jpg')
im.save('x.jpg',"JPEG", quality=70)
```

Parallel Computing: Is a computer processing technique that processes multiple parts of the program at the same time. The computer can break down multiple complex processes them in components to create a faster and more efficient processing system. This can be done in two ways synchronously and asynchronously.

Asynch: Is a type of parallel processing that allows one to go to another task or procedure in the code while the other one is finishing this is shown in our crud database where the data is being fetched asynchronously and then expressed.

This is an example from our search.html in which the search bar you can fetch data asynchronously using parallel processing allowing the computer to break down the data and giving out an output  
```
  function search_data() {
            // fetch standard requires data set to a name-value pair
            const term = document.getElementById("term");
            const body = {
                term: term.value
            };

            // fetch call with header options
            fetch('/crud/search/term/', {
                method: "POST",
                credentials: "include",
                body: JSON.stringify(body),
                cache: "no-cache",
                headers: new Headers({
                    "content-type": "application/json"
                })
            })
              **  // async then replies with response header**
                **.then(function (response) {**
                    **// prepare HTML search result container for new output**
                    **const resultContainer = document.getElementById("result");**
                    **// clean up from previous search**
                    **while (resultContainer.firstChild) {**
                        **resultContainer.removeChild(resultContainer.firstChild);**
                    }
                    // trap error response from Web API
                    if (response.status !== 200) {
                        const errorMsg = 'Database response error: ' + response.status;
                        console.log(errorMsg);
                        const div = document.createElement("div");
                        div.innerHTML = errorMsg;
                        resultContainer.appendChild(div);
                        return;
                    }
                    // response contains valid result
                    response.json().then(function(data) {
                        // loop through JSON and build HTML output
                        for (let i = 0; i < data.length; i++) {
                            const div = document.createElement("div");
                            div.innerHTML = data[i].name + ' ' + data[i].email;
                            resultContainer.appendChild(div);
                        }
                    })
                })
        }
    </script>
```  
Distributed computing: is computing done across multiple computer networks in which a group of computers works together to break down or express data. An example is the web when we deployed the website to the World Wide Web by doing so we are opening up a cluster of computers to take the code and data from our website and expressing it through python, javascript, html, and css. Although we did not implement this in our code yet maybe we could have a multiplayer game based on art to express distributed computing.


![Distributed Computing](https://composingprograms.com/img/clientserver.png)

GET: Asks the server to retrieve some sort of data.
 
POST: Is to submit and process the data into the server. 

The earliest example of this can be seen through the greet page. First we get so after the person puts in their name the server takes in that data and post which is post the data into the server or in this case on the computer. We call greet and post as ids within the HTML to express the Greet Code.
```
@app.route('/kamya', methods=['GET', 'POST'])
def kamya():
    # submit button has been pushed
    if request.form:
        name = request.form.get("name")
        if len(name) != 0:  # input field has content
            return render_template("kamya.html", name2=name)
    # starting and empty input default
    return render_template("kamya.html", name2="World")
<div class="col-12">
        <p>Hello, {{name2}}!</p>
    </div>

    <div class="col-12">
        <form action="/kamya" id="greet" method="POST" >
            <label for="name">Type a greeting name?</label>
            <input name="name" id="name">
            <input type="submit" value="Greetings!">
        </form>
    </div>
```
MVC: Model view controller

This is essentially the building blocks that you build your code with for example. By importing requests or packages within python you can be able to express and code from there because the packages have be downloaded. For example if we were to use the jokes API as an example we would say import jokes to import the list of jokes for our api then you would be able to bulid your api because now python has all the data it needs. 

```
from flask import Flask, render_template, request
from __init__ import app
import requests
from image import image_data
from crud.app_crud import app_crud
from pathlib import Path
``` 
REST: is GET,POST,PUT AND DELETE.
it is used within HTTP servers and within JSON and an example of this is within my api which generates a string of 5 random words it uses rest to get the words from json and then it expresses the json when called in the javascript by changing the DOM

```
@app.route('/kamya/',methods=['GET', 'POST'])
def kamya():
    url = "https://random-words5.p.rapidapi.com/getMultipleRandom"

    querystring = {"count":"5"}

    headers = {
    'x-rapidapi-host': "random-words5.p.rapidapi.com",
    'x-rapidapi-key': "baf45032bdmsh1fb0709d81a2d0ep1d1bfejsnb09953cc9b71"
}
    response = requests.request("GET", url, headers=headers, params=querystring)
    return render_template("kamya.html", word=response.json())
    print(response.text)
```
Attribute: Is within the HTML in which can be called upon in when changing the Dom. For example some HTML attributes can be an A tag SRC for images and href for links are all attributes in html. Here is some example code in which I call on ids within my html attributes to edit the Dom for my tip calculator.
```
 //Calculate Tip
        function calculateTip() {
            var billAmt = document.getElementById("billamt").value;
            var serviceQual = document.getElementById("serviceQual").value;
            var numOfPeople = document.getElementById("peopleamt").value;

            //validate input
            if (billAmt === "" || serviceQual == 0) {
                alert("Please enter values");
                return;
            }
            //Check to see if this input is empty or less than or equal to 1
            if (numOfPeople === "" || numOfPeople <= 1) {
                numOfPeople = 1;
                document.getElementById("each").style.display = "none";
            } else {
                document.getElementById("each").style.display = "block";
            }
```
Blueprint: Can simplify how large applications can work allowing the server to go through data more swiftly and more manageable. We imported blueprints within the crud to achieve the same effects. It includes the templates and static files to better aid the organization.
```
# blueprint defaults https://flask.palletsprojects.com/en/2.0.x/api/#blueprint-objects
app_crud = Blueprint('crud', __name__,
                     url_prefix='/crud',
                     template_folder='templates/crud/',
                     static_folder='static',
                     static_url_path='assets')
```