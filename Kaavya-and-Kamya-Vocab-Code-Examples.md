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
What is**binary/bit/byte/nibble**: It is a numbering system in computing that uses a series of**0 and 1's** which also can be classified as a bit. 0 Is when the bit is off and 1 is when the bit is on. Here is an example from the binary lab in which the lightbulb turns on when we turn on a bit and turns off the bit when we turn off the light bulb. If we use the negative one button on the top it turns on all the bits. There is 8 **bits** in a **byte** and there are four bits in a **nibble**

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

Metadata: Metadata is a set of data that describes other data. 

Example of Metadata Code:
```
 <thead>
            <tr>
                <th>Meta Data</th>
                <th>Image</th>
                <th>Data</th>
            </tr>
            </thead>
            <tbody>
            {% for image in images %}
            <tr>
                <td>
                    <div>{{image.file}}</div>
                    <div>{{image.format}}</div>
                    <div>{{image.size}}</div>
                    <div>{{image.label}}</div>
                    <div>{{image.source}}</div>
                </td>
                <td>
                    <img class="img-responsive py-3" id=img{{loop.index}} alt="" width="256" height="Auto" src="{{image.base64}}" >
                    <p hidden id="img_orig{{loop.index}}">{{image.base64}}</p>
                </td>
                <td>
                    <div class="overflow-auto" style="height: 256px">
                        <table class="table">
                            <thead>
                            <tr>
                                <th>#</th>
                                <th>{{image.mode}}</th>
                                <th>Hex Code</th>
                                <th>Binary</th>
                            </tr>
                            </thead>
                            <tbody>
                            {% for row in image.data[:256+1] %}
                            <tr>
                                <td>{{loop.index}}</td>
                                <td>{{row}}</td>
                                <td>{{image.hex_array[loop.index - 1]}}</td>
                                <td>{{image.binary_array[loop.index - 1]}}
                            </tr>
                            {% if loop.index > 256 %}
                            <tr><td>...</td><td>truncated</td><td>...</td><td>...</td></tr>
                            {% endif %}
                            {% endfor %}
                            </tbody>
                        </table>
                    </div>
                </td>
            </tr>
            {% endfor %}
            </tbody>
        </table>
```

Computer Network: A computer network is a set of computers that share resources located on a network. They use communication protocols to communicate with each other digitally

TCP/IP: TCP (Transmission Control Protocol) and IP (Internet Protocol) are communication protocols used by computers to communicate across the internet, and is also used for networking computers. 

HTTP: HTTP (HyperText Transfer Protocol) is used to exchange files on the internet and run a web browser. 

Product of TCP/IP Port Forwarding and incudes HTTP:
https://walkietalkies.cf 

CRUD: CRUD (Create, Read, Update, and Delete) is an acronym for the four functions that are needed to implement a storage application. 

Here is an example of code that involved CRUD:
```
def __init__(self, name, email, password, phone):
   self.name = name
   self.email = email
   self.password = password
   self.phone = phone

# CRUD create/add a new record to the table
# returns self or None on error
def create(self):
   try:
       # creates a person object from Users(db.Model) class, passes initializers
       db.session.add(self)  # add prepares to persist person object to Users table
       db.session.commit()  # SqlAlchemy "unit of work pattern" requires a manual commit
       return self
   except IntegrityError:
       db.session.remove()
       return None

# CRUD read converts self to dictionary
# returns dictionary
def read(self):
   return {
       "userID": self.userID,
       "name": self.name,
       "email": self.email,
       "password": self.password,
       "phone": self.phone,
       "query": "by_alc"  # This is for fun, a little watermark
   }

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

FETCH: Fetch is a command used in SQL (Structured Query Language) to retrieve rows of data. The cursor goes through each row sequentially and fetch finds the selected row from the cursor. 

API/Library: API (Application Programming Interface) is a software that allows two applications to communicate with each other in order to perform functions that allow the applications to share data. Libraries are collections of data, programs, and functions that can stored as reference for programming code. 


Method: A method is a procedure in OOP that is related to a message and an object. It is part of a class and includes any object of that class. 


API Example with method:
```
@app.route('/kaavya/',methods=['GET', 'POST'])
def kaavya():
   url = "https://quotes15.p.rapidapi.com/quotes/random/"

   headers = {
   'x-rapidapi-host': "quotes15.p.rapidapi.com",
   'x-rapidapi-key': "4bb3809bf7msh948c9bbf8c0eb81p114fecjsn20d2fe36897b"
   }

   response = requests.request("GET", url, headers=headers)
   return render_template("kaavya.html", quotes=response.json())
   print(response.text)
```

OOP: OOP (Object-Oriented Programming) is a programming model that organizes software design around objects and data, not functions and logic.

Class: A class is written to create an OOP language. 

OOP and Class Example Code that also includes CRUD:
```
class UsersAPI:
   # class for create/post
   class _Create(Resource):
       def post(self, name, email, password, phone):
           po = Users(name, email, password, phone)
           person = po.create()
           if person:
               return person.read()
           return {'message': f'Processed {name}, either a format error or {email} is duplicate'}, 210

   # class for read/get
   class _Read(Resource):
       def get(self):
           return users_all()

   # class for read/get
   class _ReadILike(Resource):
       def get(self, term):
           return users_ilike(term)

   # class for update/put
   class _Update(Resource):
       def put(self, email, name):
           po = user_by_email(email)
           if po is None:
               return {'message': f"{email} is not found"}, 210
           po.update(name)
           return po.read()

   class _UpdateAll(Resource):
       def put(self, email, name, password, phone):
           po = user_by_email(email)
           if po is None:
               return {'message': f"{email} is not found"}, 210
           po.update(name, password, phone)
           return po.read()

   # class for delete
   class _Delete(Resource):
       def delete(self, userid):
           po = user_by_id(userid)
           if po is None:
               return {'message': f"{userid} is not found"}, 210
           data = po.read()
           po.delete()
           return data
```

Objects: An object is a type of abstract data. It has a state, which is data, and a behavior, which is code. It can be a variable, data structure, function, or method. 

Procedures/Functions: A procedure is a process to which a set of commands in code is carried out and a task is performed. A function is a type of procedure that is carried out. In javascript, a function is depicted by the code func(), and in python a function is depicted by the code def. A procedure is returned when the code is instructed to leave a certain part in the procedure and go back to the main part of the procedure. 

Procedure/Function Example Code:
```
<script type="text/javascript">
   function changeImg() {
       var image = document.getElementById('myImg');
       if (image.src.match("/static/design/kaavyanomask.jpg")) {
           image.src = "/static/design/kaavyamask.jpg";
       }
       else {
           image.src = "/static/design/kaavyanomask.jpg";
       }
   }

</script>
```

Data/procedural abstraction: Data abstraction is the separation from the user interface and the internal code. Procedures are often used in data abstraction to control what happens on the user interface. For example, a procedure is used to give an output if a button is clicked on the user interface. 

Data/procedural Abstraction Example Code (Logic Gates):
```
{% set imageList = ["andgate.png", "nandgate.png", "orgate.png", "norgate.png", "xorgate.png", "notgate.png"]  %}
{% set textList = ["And Gate", "Nand Gate", "Or Gate", "Nor Gate", "Xor Gate", "Not Gate"] %}
{% set result = ["0", "1", "0", "1", "0", "1"]  %}
{% set gate = ["and0", "nand0", "or0", "nor0", "xor0", "not0"] %}
{% set textGate = ["and", "nand", "or", "nor", "xor", "not"] %}


{% block meta %}
<script>
   function myFunction(){

       // if a and b then set inner html to be 1 if true also do value
       const x = document.getElementById("boxA")
       const y = document.getElementById("boxB")
       if (x.checked && y.checked){ // if x is checked and y is checked
           document.getElementById("and").innerHTML = "1";
       }
       else { // if none or one are checked
           document.getElementById("and").innerHTML = "0";
       }
       if (!(x.checked && y.checked)){ // if not and (if none or one are checked)
           document.getElementById("nand").innerHTML = "1";
       }
       else { // if and
           document.getElementById("nand").innerHTML = "0";
       }
       if (x.checked || y.checked){ // if x or y is checked
           document.getElementById("or").innerHTML = "1";
       }
       else { // if none are checked
           document.getElementById("or").innerHTML = "0";
       }
       if (!(x.checked || y.checked)){ // if not or (if none are checked)
           document.getElementById("nor").innerHTML = "1";
       }
       else { // if one or both are checked
           document.getElementById("nor").innerHTML = "0";
       }
       if ( ( x.checked && !y.checked ) || ( !x.checked && y.checked ) ){ // if xor (if one is checked but not both)
           document.getElementById("xor").innerHTML = "1";
       }
       else { // if none or both are checked
           document.getElementById("xor").innerHTML = "0";
       }
       if (!x.checked){
           document.getElementById("not").innerHTML = "1";
       }
       else {
           document.getElementById("not").innerHTML = "0";
       }
   }
</script>
{% endblock %}

<h1 class="text-center">Logic Gates Lab</h1>
<div class="row">
   <div class="col-3">
       <form name="form" method="POST">
           <label>
               <span>A</span>
               <input type="checkbox" name="A" class="inline checkbox" id="boxA" value="1">
           </label>

           <label>
               <span>B</span>
               <input type="checkbox" name="B" class="incline checkbox" id="boxB" value="1">
           </label>

           <input type="button" onclick="myFunction()" value="Show">
       </form>
   </div>
   <table>
   <div class="col-9">
       {% for item in imageList %}
       <tr>
           <td class="col-3">
               <img class="img-fluid" id="{{ gate[loop.index0] }}" alt="" width="256" height="Auto" src="/static/assets/images/{{ item }}" >
           </td>
           <td class="col-3"> {{ textList[loop.index0] }}</td>
           <td id="{{ textGate[loop.index0] }}" class="col-3">{{ result[loop.index0] }}</td>
       </tr>
       {% endfor %}
       </table>
</div>
```

Sort: Sorting is an algorithm that puts lists in a specific order. 

Search-Linear/Binary: Binary search is when a set of data is divided in half over and over again until the desired data value is found. Linear search is when each value in a data set is examined in order until a match is made with the desired value. Linear search helps find out the length of the data set. 

Linear Search and Sorting Code Example:
```
def users_all_sql():
   table = db.session.execute('select * from users')
   json_ready = sqlquery_2_list(table)
   return json_ready


# SQLAlchemy extract users from database matching term
def users_ilike(term):
   """filter Users table by term into JSON list (ordered by User.name)"""
   term = "%{}%".format(term)  # "ilike" is case insensitive and requires wrapped  %term%
   table = Users.query.order_by(Users.name).filter((Users.name.ilike(term)) | (Users.email.ilike(term)))
   return [peep.read() for peep in table]


# SQLAlchemy extract single user from database matching ID
def user_by_id(userid):
   """finds User in table matching userid """
   return Users.query.filter_by(userID=userid).first()


# SQLAlchemy extract single user from database matching email
def user_by_email(email):
   """finds User in table matching email """
   return Users.query.filter_by(email=email).first()

# ALGORITHM to convert the results of an SQL Query to a JSON ready format in Python
def sqlquery_2_list(rows):
   out_list = []
   keys = rows.keys()  # "Keys" are the columns of the sql query
   for values in rows:  # "Values" are rows within the SQL database
       row_dictionary = {}
       for i in range(len(keys)):  # This loop lines up K, V pairs, same as JSON style
           row_dictionary[keys[i]] = values[i]
       row_dictionary["query"] = "by_sql"  # This is for fun a little watermark
       out_list.append(row_dictionary)  # Finally we have a out_list row
   return out_list
```