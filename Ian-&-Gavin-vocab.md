# **Ian & Gavin Vocabulary Competency**
## Binary/Hexadecimal
### Definition
Binary is a numeric system that uses digits 0 and 1

Hexadecimal is a numeric system that have 16 as its base. It uses digits from 0 to 9 and then a through f after.

```
<button class="button1" style=
        "color: #ffffff;
    width: 50%;
    height:50px;
    border-radius: 10px;
    text-align: center;
    font-weight: 600;
    background-color: #1261A0 ;
    text-decoration: none;">
    <a class="button1" href="/GavinAboutMe/">New Show</a>
</button>
```


## Bit
### Definition
One digit of a binary

```
const BITS = '{{ BITS }}'; let max = '{{ MAX }}'; let MAX = parseInt(max, 10);
// return string with current value of each bit
function getBits() {
    let bits = "";
    for(let i = 0; i < BITS; i++) {
        bits = bits + document.getElementById('digit' + i).value;
    }
    return bits;
```


## Nibble
### Definition
4 bits or half a byte


## Byte
### Definition
8 bits


## Lossless/Lossy Compression
### Definition
Lossless compression is a form of compression where the file size is reduced with no loss of data or quality.

Lossy compression is a form of compression where the file size is reduced by removing data which cannot be reversed


## Metadata
### Definition
A set of data that gives information on another set of data

```
<td>
    <div>{{image.file}}</div>
    <div>{{image.format}}</div>
    <div>{{image.size}}</div>
    <div>{{image.label}}</div>
    <div>{{image.source}}</div>
</td>
```


## Computer Network
### Definition
A set of computer sharing data with each other electronically


## Parallel/Distributed computing
### Definition
Parallel computing is when a large task is separated into smaller ones that is done simultaneously by different systems.

Distributed computing is when multiple systems share resources to do a task.


## Protocol
### Definition
A set of rules that determine how data is transferred over the internet


## TCP/IP
### Definition
TCP also known as Transmission Control Protocol is an IP that connects a server with the client.

IP also known as Internet protocol is a set of rules for routing packets of data so they can travel across networks to reach their destination.


## HTTP
### Definition
HTTP also known as HyperText Transfer Protocol is the protocol that allows users to get web pages from a web server. It also allows web servers to send data back to the user.

```
url = "https://movie-database-imdb-alternative.p.rapidapi.com/"
```

## Get
### Definition
A command used by a user to request data from a web server

```
response = requests.request("GET", url, headers=headers, params=querystring)
```


## POST
### Definition
A command used by a user to send data to a web server


## MVC
### Definition
MVC, an acronym that stands for Model, View, and Controller which is a design pattern that defines the relationship between user interfaces and data bases.


## CRUD
### Definition
Create Read Update Delete, its an operation of persistent storage

```
<form method="POST" ID="create" action={{url_for('crud.create')}} >
```
```
<form method="POST" ID="read" action={{url_for('crud.read')}} >
```
```
<form method="POST" ID="update" action={{url_for('crud.update')}} >
```
```
<form method="POST" ID="read" action={{url_for('crud.delete')}} >
```


## FETCH
### Definition
Gaining data from a software program or script, when gained it's moved to an alternate location or displayed


## Async
### Definition
Executing a block or line of code that without stopping the thread where the action is occurring


## REST
### Definition
Representational state transfer, to guide the design and development of architecture


## API/Library
### Definition
Part of the library that the user is able to see, contains classes and functions users have access to


## OOP
### Definition
Object-oriented programming, 


## Class
### Definition
A blueprint that defines methods and variables that are common to all the objects of a certain kind


## Attribute
### Definition
A property or characteristic, may also be a container for the property of an object


## Method
### Definition
A procedure linked to a message and an object, allows sending objects to invoke behavior of that object 


## Object
### Definition
A collection of properties, properties contain the info of a name, a key, and or a value


## Procedures/Functions
### Definition
A piece of code defined that is able to run multiple times, functions need input and output while procedures can run code without having input or output


## Data/procedural Abstraction
### Definition
Data abstraction is the separation of logical properties of data, procedural abstraction is the separation of logical properties of actions 


## Sort
### Definition
An algorithm that allows elements to be put into a listed order


## Search-Linear/Binary
### Definition 
Linear search is finding an element in a list sequentially until its found, Binary search is finding the middle element recursively


## Blueprints
### Definition 
A plan or outline used in order to build the architecture of a software process