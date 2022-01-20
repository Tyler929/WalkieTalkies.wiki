# Reference:
- Binary/Hexadecimal, Bit, Nibble, Byte
- Data, Data Abstraction
- Lossless/Lossy Compression
- Metadata
- Computer Network, Parallel/Distributed computing
- Protocol, TCP/IP, HTTP, GET, POST
- Library, Dependencies, Import
- Web API, REST, FETCH, Async, Request, Response
- Blueprints
- MVC
- Code Sequence, Procedures/Functions, Procedural Abstraction
- OOP, Class, Attribute, Method, Object
- CRUD
- Sort, Search-Linear/Binary
 






# Binary/Hexadecimal, Bit, Nibble, Byte 
- **Binary:** based around a 2 digit system of 0s and 1s that represent data
- **Hexadecimal:** based around 0-9 and A-F characters that represent data
- **Byte:** consists of 8 bits
- **Bit:** unit of data that is made up of binary
- **Nibble:** Half of a byte (4 bits)
- **Ex:** [binary.html](https://github.com/katiehickman/m224_seals/blob/main/templates/binary.html#L28)

**Data, Data Abstraction:** Reduces complexity, hides unnecessary details and helps us focus on the main idea.

# Lossless/Lossy Compression
**Lossless compression** reduces the number of bits stored or transmitted while guaranteeing complete reconstruction of the original data. Everything in the data can be recovered as the original.

**Lossy compression** significantly reduces the number of bits stored or transmitted, only allowing for the reconstruction of the most important details. 

**Metadata:** Data, or background information about certain data. 
- **Ex:** [RGB Lab Code](https://drive.google.com/file/d/1l8uRnTh6FGXMLXf24Frtr56xy2bbJlj_/view?usp=sharing) and [RGB image on website](https://drive.google.com/file/d/1WKKz2eWaX_v9P92rXh2PeYQ86zHK-QTl/view?usp=sharing)


**TCP/IP:** The two primary components of the Internet Protocol suite and allows for computers to communicate across the Internet and networks.

**Hypertext Transfer Protocol:** a protocol that lets us view and uploads web pages and files on the Web

**Parallel Computing:** Breaking a task into smaller parts by using several processors or computers all working on the same task, similar to distributed computing but includes processors

**Distributed Computing:**  Multiple computers running on the same system

**Computer Network:** Interconnected computer networks that can exchange data and share resources with each other. 

**Library:** A library lets coders use already existing code in collections to make coding easier and more efficient. Coders can also code with confidence. 
	[Flask Libraries](https://github.com/Athena9355/Fire-Alarm/blob/212503475125ca87e9edb79ad2cda05222b2bec7/crud/app_crud.py#L2)

**Dependencies:** A specific function or library required for a part of the code to run properly
[Extending](https://github.com/Athena9355/Fire-Alarm/blob/212503475125ca87e9edb79ad2cda05222b2bec7/templates/aadya.html#L4)

**GET and POST:**
- **Get:** Requests data from the server
- **Post:** Submits data into the server 
- **Ex:** [main.py](https://github.com/Tyler929/WalkieTalkies/blob/main/main.py#L65)

**Import:** Importing allows references to external code or libraries, which makes coding much easier.
[Importing](https://github.com/Athena9355/Fire-Alarm/blob/212503475125ca87e9edb79ad2cda05222b2bec7/templates/aadya.html#L4)



# Web API, REST, FETCH, Async, Request, Response
**API:** Application Program Interface, more specifically a web API is one that is accessed over the internet by HTTP. It’s similar to a library in the fact that it is technically stored externally in a different location, but different in that it requires a connection to use it, whereas if the library is already installed, the program should be able to run it. One example of this is rapidapi APIs. In this example specifically, it grabs it from the “url = https://trivia-by-api-ninjas.p.rapidapi.com/v1/trivia” part and has parameters afterwards to set up the rest of the API for the person to use on their website before returning it to the frontend HTML page.
[Example Lines 60-69](https://github.com/MadCacti/PARK-tech/blob/main/main.py#L60)

**REST:** Somewhat of a standardization of APIs(from what I know) and is simply a set of constraints for APIS. Can use, GET, PUT, POST, DELETE which is similar to the CRUD model of Create, Read, Update, Delete.

**FETCH/Async:** With Fetch, you get a response and then process that response to look at data within it. Fetch also allows for an asynchronous operation between Javascript and backend where you don't have to wait for the result. Asynchronous data access occurs within our database, and here's a link to our [crud directory with the search operation](https://github.com/Tyler929/WalkieTalkies/tree/main/crud).


**Request/Response:** They go hand-in-hand similar to GET and POST
[GET and POST Functions](https://github.com/Athena9355/Fire-Alarm/blob/212503475125ca87e9edb79ad2cda05222b2bec7/main.py#L158)

**Blueprints:** In terms of how it goes with Flask, a Blueprint is similar to the {% extends ____.html %} but at a much greater degree in a sense that it will rewrite the overall application or website that exists depending on the blueprint. For instance in both init.py(initialization python files) for the nighthawk_csp website,  it imports and utilizes Blueprints to change the directory to use as its static, template, and main folder.
[2021’s init.py](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/y2021/__init__.py)
[2022’s init.py](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/y2022/__init__.py)
 
**MVC:** Model-View-Control, a design approach/pattern. The model represents the backend, javascript, or python function handling the data. The View part is mainly the HTML, which takes in the input. The Control sends the input value to the backend and returns the output. 
* Our whole CRUD Database is an example of this: The model is the backend code of the database, the view is the crud.html and search.html pages. Lastly, the Control is entering the input and receives the output. [MVC Implemented in CRUD](https://github.com/Athena9355/Fire-Alarm/commit/af58b7e43a8cabb66942afd01b8e6c66e0d2d7bf)

# Procedures/Procedural Abstraction/ Code Sequence
**Procedures**: Procedures contain 3 main steps. The first step is naming the procedure, which you need to do because you want to name it something logical based on what the procedure does. The next step is determining the parameters. Parameters are numbers within the parentheses in a procedure. An example of a procedure is add(3,4), where 3 and 4 are the arguments, and summarize(num1, num2), where num1 and num2 are the parameters. The last step in the procedure is to add a return value, which ends the procedure. The return value is basically an output.
[API Procedure](https://github.com/Athena9355/Fire-Alarm/blob/212503475125ca87e9edb79ad2cda05222b2bec7/templates/aadya_aboutme_api.py#L3)

**Procedural Abstraction:** Is simply the act of creating and utilizing procedures. For instance in [this file](https://github.com/MadCacti/PARK-tech/blob/main/main.py) throughout lines 86 to 216, there is a frequently used algorithm that essentially averages values, but is used repetitively. Instead what can be done is that a procedure can be used and called whenever that calculation is needed. A procedure in here is in fact being made in lines 78-83, but was commented out to experiment with how to use the procedure properly.

**Code Sequence:** The intended way code should run in step by step directions. For example, you can’t display a sum before the calculation is done. If display(sum) was shown before “sum = x + y” you would simply only get an output of 0, which is not the intended outcome.
Example: 
```
sum = 0
x = 2
y = 4
sum = x + y
display(sum) 
```

# OOP, Class, Attribute, Method, Object
**OOP:** Object Oriented Programming, essentially a programming language in which is based around Classes and Objects, which are the variables and such that are ‘utilized’ by functions and in a sense generalized by Classes based on what happens to those objects.

**Class:** data and functions
Ex: [model.py](https://drive.google.com/file/d/1FitN3vJsLvuSDaniEhoQZX797_79VdsA/view?usp=sharing)


**Attribute:** Anything that defines an object, element or file in code. It could be set to specific values or simply a name for later usage. For example in javascript, the line “var x = document.getElementById(id)” will assign the variable x to whatever value is given in some part of the html part itself. An example in one of our code is [here](https://github.com/MadCacti/PARK-tech/blob/main/templates/isbn.html#L12) where the variable “isbn” is assigned whatever value is imputed into the <input> with the id of “isbninput”.

**Method:** A method is like a function in javascript where it is only to run when it is called. In the same example for Attribute, the function “initialize” is a method that is called on the click of the button “Find”.

**Object:** As explained above, an object is a variable that has certain properties or attributes which can be utilized through methods and functions. Not often, but sometimes the object’s properties are through metadata of the object to provide necessary information for the method to utilize the object. 
An object of the class Users is being created. This object is the database: https://github.com/Athena9355/Fire-Alarm/blob/212503475125ca87e9edb79ad2cda05222b2bec7/crud/model.py#L35 

**CRUD:** CRUD stands for Create, Read, Update, Delete. This includes the [model.py](https://github.com/Tyler929/WalkieTalkies/blob/main/crud/model.py) python file and the [app_crud.py](https://github.com/Tyler929/WalkieTalkies/blob/main/crud/app_crud.py) python file. It also has a templates directory with [crud.html](https://github.com/Tyler929/WalkieTalkies/blob/main/crud/templates/crud/crud.html) and [search.html](https://github.com/Tyler929/WalkieTalkies/blob/main/crud/templates/crud/search.html). The model.py file is the backend definition, which means defining table class and functions for CRUD operations. The crud.html file is the view, which is the frontend html. The app_crud.py is the backend form request and API, which also has routes between model and view.

**Sort:** Sorting helps organize a list or set of items in a specific order. Efficient sorting is important for optimizing the efficiency of other algorithms that require data to be organized.

**Search-Linear/Binary:** Binary Search works by identifying a middle number and splitting the list of numbers into 2 bounds. It repeatedly continues this pattern until the desired number is found. 
