## Done with other OO's 

# Binary/Hexadecimal, Bit, Nibble, Byte (Aadya)
- **Binary:** based around a 2 digit system of 0s and 1s that represent data
- **Hexadecimal:** based around 0-9 and A-F characters that represent data
- **Byte:** consists of 8 bits, like `01110100`
- **Bit:** unit of data that is made up of binary. Each individual digit above is a bit.
- **Nibble:** Half of a byte (4 bits), for example above it would be `0111` and `0100`
<br>

![](https://circuitglobe.com/wp-content/uploads/2016/09/hexadecimal-to-binary-conversion-examples-3.jpg)

## Data, Data Abstraction (Aadya)
Reduces complexity, hides unnecessary details and helps us focus on the main idea.

![](https://sqlmentalist.files.wordpress.com/2011/12/image6.png)

# Lossless/Lossy Compression 
## Lossless compression (Aadya)
Reduces the number of bits stored or transmitted while guaranteeing complete reconstruction of the original data. Everything in the data can be recovered as the original.

## Lossy compression (Aadya)
Significantly reduces the number of bits stored or transmitted, only allowing for the reconstruction of the most important details. 

![](https://gisgeography.com/wp-content/uploads/2015/09/Lossy-vs-Lossless-334x425.png)

## Metadata (Katie)
Data, or background information about certain data. 
<img width="1192" alt="Screen Shot 2022-01-18 at 1 54 57 PM" src="https://user-images.githubusercontent.com/45216311/150406962-cbe408fd-6066-4d7d-a8c2-d2beefa70d2a.png">
<img width="864" alt="Screen Shot 2022-01-18 at 1 50 06 PM (1)" src="https://user-images.githubusercontent.com/45216311/150406768-84966b16-627a-4d9f-b5e9-d330d3a85f30.png">
<img width="864" alt="Screen Shot 2022-01-18 at 1 50 06 PM" src="https://user-images.githubusercontent.com/45216311/150406339-1682bc54-ce13-446c-87c7-ffc838f316f8.png">

## Protocol (Katie)
An official procedure or system of rules that act as guidelines for computers systems and networks like HTTP, HTTPS, etc.

## TCP/IP (Katie)
TCP (Transmission Control Protocol) and IP (Internet Protocol) are the two primary components of the Internet Protocol suite and allow for computers to communicate across the Internet and networks.

## Hypertext Transfer Protocol (Katie)
A protocol that lets us view and uploads web pages and files on the Web

## Parallel Computing (Katie)
Breaking a task into smaller parts by using several processors(on one computer) or computers all working on the same task, similar to distributed computing but includes processors

## Distributed Computing (Katie)
Similar to parallel computing, but only uses several computers. Computing done across multiple computer networks were computers work together to break down data.

![](https://www.oreilly.com/library/view/distributed-computing-in/9781787126992/assets/e1153739-f551-4f1f-a44a-8effcd193099.png)

## Computer Network (Katie)
Interconnected computer networks that can exchange data and share resources with each other. 

## Library (Katie)
A library lets coders use already existing code in collections to make coding easier and more efficient. Coders can also code with confidence.
Ex: Flask, Flask_restful and requests are all considered libraries here. 
```
from flask import Blueprint, render_template, request, url_for, redirect, jsonify, make_response
from flask_restful import Api, Resource
import requests
```

## Dependencies (Katie)
A specific function or library required for a part of the code to run properly
i.e. getting an error such as "module not found" would be a result in you not having a specific library installed or imported correctly. 

## GET and POST: (Katie)
- **Get:** Requests data from the server
- **Post:** Submits data into the server 
Ex: When creating an app route for the website, some methods can be established like GET and POST to 
```
@app.route('/katie', methods=['GET', 'POST'])
```

## Import (Raiden)
Importing allows references to external code or libraries, which makes coding much easier.
Ex: From the same example, you can import from a library when you need specific functions and other things.
```
from flask import Blueprint, render_template, request, url_for, redirect, jsonify, make_response
from flask_restful import Api, Resource
import requests
```



# Web API, REST, FETCH, Async, Request, Response
## API (Raiden)
Application Program Interface, more specifically a web API is one that is accessed over the internet by HTTP. It’s similar to a library in the fact that it is technically stored externally in a different location, but different in that it requires a connection to use it, whereas if the library is already installed, the program should be able to run it. One example of this is rapidapi APIs. In this example specifically, it grabs it from the “url = https://trivia-by-api-ninjas.p.rapidapi.com/v1/trivia” part and has parameters afterwards to set up the rest of the API for the person to use on their website before returning it to the frontend HTML page.
```
@app.route('/kurtis/')
def kurtis():

    url = "https://trivia-by-api-ninjas.p.rapidapi.com/v1/trivia"
    querystring = {"category":"sciencenature","limit":"1"}
    headers = {
        'x-rapidapi-host': "trivia-by-api-ninjas.p.rapidapi.com",
        'x-rapidapi-key': "6279ac9b7amsh7dc015c7d7746fbp1f4d65jsn125b0c500438"
    }
    response = requests.request("GET", url, headers=headers, params=querystring)
    output = json.loads(response.text)
    print(output)
    return render_template("profiles/kurtis.html", question=output)
```

## REST (Raiden)
Somewhat of a standardization of APIs(from what I know) and is simply a set of constraints for APIS. Can use, GET, PUT, POST, DELETE which is similar to the CRUD model of Create, Read, Update, Delete.

## FETCH/Async (Aadya)
With Fetch, you get a response and then process that response to look at data within it. Fetch also allows for an asynchronous operation between Javascript and backend where you don't have to wait for the result. Asynchronous data access occurs within our database.

## Request/Response (Raiden)
They go hand-in-hand similar to GET and POST
```
@app.route('/aadya_aboutme_api', methods=['GET', 'POST'])
def api_translator():
    number = " "
    if request.form:
        english_text = request.form.get("translate")
        number = get_numberfact(english_text)
        if number != 0:  # input field has content
            print("Please enter an input")
        print(number)

    return render_template("aadya.html", fact=number)
```

## Blueprints (Raiden)
In terms of how it goes with Flask, a Blueprint is similar to the {% extends ____.html %} but at a much greater degree in a sense that it will rewrite the overall application or website that exists depending on the blueprint. For instance in both init.py(initialization python files) for the nighthawk_csp website,  it imports and utilizes Blueprints to change the directory to use as its static, template, and main folder.
2021’s init.py:
```
from flask import Blueprint, render_template

y2021_bp = Blueprint('y2021_repos', __name__,
                     url_prefix='/y2021',
                     template_folder='templates',
                     static_folder='static', static_url_path='/static/assets')


@y2021_bp.route('/repos')
def repos():
    return render_template("course/repos.html")
```

2022’s init.py:
```
from flask import Blueprint, render_template

app_y2022 = Blueprint('y2022', __name__,
                      url_prefix='/y2022',
                      template_folder='templates',
                      static_folder='static', static_url_path='/static/assets')
```
 
## MVC (Aadya)
Model-View-Control, a design approach/pattern. The model represents the backend, javascript, or python function handling the data. The View part is mainly the HTML, which takes in the input. The Control sends the input value to the backend and returns the output. 
* Our whole CRUD Database is an example of this: The model is the backend code of the database, the view is the crud.html and search.html pages. Lastly, the Control is entering the input and receives the output. [MVC Implemented in CRUD](https://github.com/Athena9355/Fire-Alarm/commit/af58b7e43a8cabb66942afd01b8e6c66e0d2d7bf)

# Procedures/Procedural Abstraction/ Code Sequence
##Procedures (Aadya)
Procedures contain 3 main steps. The first step is naming the procedure, which you need to do because you want to name it something logical based on what the procedure does. The next step is determining the parameters. Parameters are numbers within the parentheses in a procedure. An example of a procedure is add(3,4), where 3 and 4 are the arguments, and summarize(num1, num2), where num1 and num2 are the parameters. The last step in the procedure is to add a return value, which ends the procedure. The return value is basically an output.
Example Procedure:
```
import requests
def get_numberfact(english_test):

    english_test_final = str(english_test)

    url = "https://numbersapi.p.rapidapi.com/" + english_test_final + "/math"

    querystring = {"fragment":"true","json":"true"}

    headers = {
        'x-rapidapi-host': "numbersapi.p.rapidapi.com",
        'x-rapidapi-key': "72ed5e9bb2mshcd00aff882afab9p1a2357jsnf95bed300a3a"
    }

    responses = requests.request("GET", url, headers=headers, params=querystring)
    jsonResponse = responses.json()
    for key, value in jsonResponse.items():
        return value

```

## Procedural Abstraction (Raiden)
Is the act of creating and utilizing procedures. For example, a frequently used algorithm that does the same action exists, but is used repetitively. Instead what can be done is that a procedure can be used and called whenever that task needs to be completed. An example is as if
```
fivestars_list = []
fourstars_list = []
threestars_list = []
twostars_list = []
onestar_list = []

@app.route('/rating_test/')
def rating_test():
    total = len(onestar_list) + len(twostars_list) + len(threestars_list) + len(fourstars_list) + len(fivestars_list)
    sum = len(onestar_list) + len(twostars_list) * 2 + len(threestars_list) * 3 + len(fourstars_list) * 4 + len(fivestars_list) * 5
    if total != 0:
        average = sum / total
        average = round(average, 2)
    else:
        average = 0
```

As seen in the code, it essentially is an averager for multiple lists which includes ratings for something. However, this may(and is) used repetitively, and what can be done instead is:
```
def averagecalc():
    average = 0
    total = len(onestar_list) + len(twostars_list) + len(threestars_list) + len(fourstars_list) + len(fivestars_list)
    sum = len(onestar_list) + len(twostars_list) * 2 + len(threestars_list) * 3 + len(fourstars_list) * 4 + len(fivestars_list) * 5
    if total != 0:
        average = sum / total
    else:
        average = 0
```

and simply have the function be run everytime instead of rewriting it all over. This may not work correctly due to the setup, but is a work in progress


## Code Sequence (Raiden)
The intended way code should run in step by step directions. For example, you can’t display a sum before the calculation is done. If display(sum) was shown before “sum = x + y” you would simply only get an output of 0, which is not the intended outcome.
Example: 
```
sum = 0
x = 2
y = 4
sum = x + y
display(sum) 
```

# OOP, Class, Attribute, Method, Object
## OOP (Katie)
Object Oriented Programming, essentially a programming language in which is based around Classes and Objects, which are the variables and such that are ‘utilized’ by functions and in a sense generalized by Classes based on what happens to those objects.

## Class (Katie)
Data and functions.
Ex: [model.py](https://drive.google.com/file/d/1FitN3vJsLvuSDaniEhoQZX797_79VdsA/view?usp=sharing)
<img width="623" alt="Screen Shot 2022-01-19 at 1 04 35 PM" src="https://user-images.githubusercontent.com/45216311/150475302-eafb7222-21bc-4a1d-8c34-d5104c7e6271.png">

## Attribute (Raiden)
Anything that defines an object, element or file in code. It could be set to specific values or simply a name for later usage. For example in javascript, the line “var x = document.getElementById(id)” will assign the variable x to whatever value is given in some part of the html part itself. An example in one of our code is: 
```
<script>
       function initialize() {
            var viewer = new google.books.DefaultViewer(document.getElementById('viewerCanvas'));
            var isbn = document.getElementById('isbninput').value;
            viewer.load('ISBN:' + isbn);
        }
</script>
<input placeholder="enter ISBN here" id="isbninput">
<button type="button" onclick="initialize()">Find</button>
```
 where the variable “isbn” is assigned whatever value is imputed into the <input> with the id of “isbninput”.

## Method (Raiden)
A method is like a function in javascript where it is only to run when it is called. In the same example above, the function “initialize” is a method that is called on the click of the button “Find”.

## Object (Aadya)
As explained above, an object is a variable that has certain properties or attributes which can be utilized through methods and functions. Not often, but sometimes the object’s properties are through metadata of the object to provide necessary information for the method to utilize the object. 
An object of the class Users is being created. This object is the database: 
```
    # constructor of a User object, initializes of instance variables within object
    def __init__(self, name, fav_res, fav_food):
        self.name = name
        self.fav_res = fav_res
        self.fav_food = fav_food
```

## CRUD (Katie)
CRUD stands for Create, Read, Update, Delete. This includes the [model.py](https://github.com/Tyler929/WalkieTalkies/blob/main/crud/model.py) python file and the [app_crud.py](https://github.com/Tyler929/WalkieTalkies/blob/main/crud/app_crud.py) python file. 

<img width="270" alt="srenaj1" src="https://user-images.githubusercontent.com/45216311/150409893-78102b18-fc1e-45ba-b9ef-5fcc53582316.PNG">

It also has a templates directory with [crud.html](https://github.com/Tyler929/WalkieTalkies/blob/main/crud/templates/crud/crud.html) and [search.html](https://github.com/Tyler929/WalkieTalkies/blob/main/crud/templates/crud/search.html). 

<img width="324" alt="screenso" src="https://user-images.githubusercontent.com/45216311/150410035-d5e1fe04-00fc-48ff-9a77-ef8ef419028a.PNG">

The model.py file is the backend definition, which means defining table class and functions for CRUD operations. The crud.html file is the view, which is the frontend html. The app_crud.py is the backend form request and API, which also has routes between model and view.

## Sort (Katie)
Sorting helps organize a list or set of items in a specific order. Efficient sorting is important for optimizing the efficiency of other algorithms that require data to be organized.

![](https://www.displayr.com/wp-content/uploads/2018/05/data-sorting-example.png)

## Search-Linear/Binary (Katie)
Binary Search works by identifying a middle number and splitting the list of numbers into 2 bounds. It repeatedly continues this pattern until the desired number is found. 




