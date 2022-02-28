## 1 Minute Video: https://www.loom.com/share/52a2145758c1432e8b7eec24cf662178
[Create Task Video](https://drive.google.com/file/d/19WveZC_9lHEb9BbEP6NmZ4k68LnXI8TT/view?usp=sharing)

# PBL Feature: Collectable Recommendation Filter

Description: 
> Users are given a tree structure survey in which they will select a series of options based on their interests which finally displays a recommendation. The **GOAL** is to provide users with a Funko Pop recommendation that will be based on the answers that they choose and in this case, will display a Funko Pop that we think they will like.   

***

### Inspiration/Layout Idea
We will use the idea of a binary tree or a tree format in general. This will have different branches which will eventually lead to an outcome or in this case, a recommendation. 

Binary Tree Layout
> ![](https://media.geeksforgeeks.org/wp-content/cdn-uploads/binary-tree-to-DLL.png)

Tree Structure/Brainstorming Web Layout
> ![](https://www.researchgate.net/profile/Masoud-Sattari/publication/271952500/figure/fig1/AS:392074961670149@1470489363273/Simple-tree-structure-of-activities.png)

***


## Plan: Use a series of buttons in a tree-like format which finally leads to a collection of funkos to choose from. 
Here is our tree structure plan and what we imagine implementing into our website: 

> ![IMG_5445 HEIC](https://user-images.githubusercontent.com/89277966/153532546-2d0c0d0e-c098-401e-b7ff-ad47af59af4f.jpg)

***

### Week 9 Plan: 
1. Create Plan and outline on the Wiki. Include Images. 
2. Plan for the next 3 weeks.
3. Create a wireframe.
![Funko Pop Recommendations Wireframe](https://cdn.discordapp.com/attachments/645054705847762944/941596065755447306/unknown.png)
4. Begin the code. 

### Week 10 Plan: 
1. Continue working on create-task plan and make more branches for the trees. 
2. Insert/substitute photos in for buttons.
3. Clean/Polish up the page.

### Week 11 Plan: 
1. Re-set up deployment instance again (deleted because I thought it was charging money).
2. Get domain and everything up and running again with updated website. 
3. Clean up make the website look better, fix bugs, organize for final submit. 


***


## For the Future:

### Create Performance Task General Requirements 

You will be provided with a significant amount of class time during the remainder of the trimester to complete and submit the following

1. Final program code (created independently or collaboratively) 
2. A video that displays the running of your program and demonstrates functionality you developed (created independently) 
3. Written responses to all the prompts in the performance task (created independently)

***


## Written Portion

### 3a. Provide a written response that does all three of the following: 
#### i. Describes the overall purpose of the program
The overall purpose of the program is to help the users of the website choose a Funko Pop they like based on their opinion of different shows.
#### ii. Describes what functionality of the program is demonstrated in the video
My partner and I made a survey based on the binary tree concept where we start from a few different choices and slowly narrow them down to help the user choose their best options. We did this by putting images on a html file that directs to different files based on what the user chooses, the content presented is slowly narrowed down until the user reaches the end and have their results displayed.
#### iii. Describes the input and output of the program demonstrated in the video
The input of the program is the user's opinion or their mouse clicking on the opinions given by the pictures. The output of the program is information on products that the user would most likely want based on their opinion.


### 3b. Capture and paste two program code segments you developed during the administration of this task that contain a list (or other collection type) being used to manage complexity in your program.
#### i. The first program code segment must show how data have been stored in the list. 
```
def recommendations():
    topic = [
        {"topic": "/static/assets/LGcreatetask/animebutton.PNG", "file": "/subcategories1/"},
        {"topic": "/static/assets/LGcreatetask/fortnitebutton.PNG", "file": "/subcategories2/"},
        {"topic": "/static/assets/LGcreatetask/marvelbutton.PNG", "file": "/subcategories3/"},
        {"topic": "/static/assets/LGcreatetask/starwarsbutton.PNG", "file": "/subcategories4/"},
    ]
    return render_template("LGcreatetask/recommendations.html", topic=topic)
```
#### ii. The second program code segment must show the data in the same list being used, such as creating new data from the existing data or accessing multiple elements in the list, as part of fulfilling the program’s purpose
```
<div class="buttons">
    {% for x in topic %}
    <!--    iteration that puts dictionary under route in main.py repeatedly inside "buttons" css-->
    <div>
        <a href="{{x['content']}}">
            <img src={{x["topic1"]}} alt="none" style="height: 180px;">
        </a>
    </div>
    {% endfor %}
```
#### iii. Identifies the name of the list being used in this response
"topic"
#### iv. Describes what the data contained in the list represent in your program
The data contained in the list are image file names and directory to different html pages
#### v. Explains how the selected list manages complexity in your program code by explaining why your program code could not be written, or how it would be written differently, if you did not use the list
The list manages complexity in my program by making iteration possible. Without the list I would have to list out each image url and app route in the html file itself and add css to each of them, but with the list I can just loop the image url and app routes I want in my html with a few lines of code.

### 3c. Capture and paste two program code segments you developed during the administration of this task that contain a student-developed procedure that implements an algorithm used in your program and a call to that procedure.
#### i. The first program code segment must be a student-developed procedure that
- [ ] Defines the procedure’s name and return type (if necessary) 
- [ ] Contains and uses one or more parameters that have an effect on the functionality of the procedure
- [ ] Implements an algorithm that includes sequencing, selection, and iteration
#### ii. The second program code segment must show where your student-developed procedure is being called in your program
#### iii. Describes in general what the identified procedure does and how it contributes to the overall functionality of the program
#### iv.  Explains in detailed steps how the algorithm implemented in the identified procedure works. Your explanation must be detailed enough for someone else to recreate it.

### 3d. Provide a written response that does all three of the following:
#### i. Describes two calls to the procedure identified in written response 3c. Each call must pass a different argument(s) that causes a different segment of code in the algorithm to execute.
First call: 
Second call: 
#### ii. Describes what condition(s) is being tested by each call to the procedure
Condition(s) tested by the first call:
Condition(s) tested by the second call:
#### iii. Identifies the result of each call
Result of the first call:
Result of the second call:

## Written Portion

### 3a. Provide a written response that does all three of the following: 
#### i. Describes the overall purpose of the program: to provide users with a Funko Pop recommendation that will be based on the answers that they choose and in this case, will display a Funko Pop that we think they will like.   

#### ii. Describes what functionality of the program is demonstrated in the video
We were inspired by the idea of the binary tree and were able to successfully implement a similar format into our own website. Essentially, users are directed to a page in which they have a list of choices and choose one of the four options. When this is done the user is redirected, and another few options are displayed. The user chooses one based on their liking and interests and finally the recommended Funko Pops are displayed based on what they chose. 
#### iii. Describes the input and output of the program demonstrated in the video
The input of the program is the user's opinion or their mouse clicking on the opinions given by the pictures. The output of the program is information on products that the user would most likely want based on their opinion.


### 3b. Capture and paste two program code segments you developed during the administration of this task that contain a list (or other collection type) being used to manage complexity in your program.
#### i. The first program code segment must show how data have been stored in the list. 
```
<h1 style="text-align: center; color: white;">Star Wars Categories</h1>
<div class="dropdown">
    <input src="/static/assets/LGcreatetask/darksidebutton.png" alt="none" type="image" onclick="myFunction()" class="dropbtn">
    <div id="myDropdown" class="dropdown-content">
        <a href="https://www.amazon.com/Funko-POP-Star-Wars-428/dp/B0949D58GK/ref=sr_1_2?keywords=darth+vader+funko+pop&qid=1646039046&sprefix=Darth+Vader%2Caps%2C136&sr=8-2">Darth Vader</a>
        <a href="https://www.amazon.com/Funko-Pop-Deluxe-Star-Wars/dp/B09DL7PWXN/ref=sr_1_1?crid=11EFJ9HM6N711&keywords=darth+maul+funko+pop&qid=1646039070&sprefix=darth+maul+funko+pop%2Caps%2C126&sr=8-1">Darth Maul</a>
        <a href="https://www.amazon.com/Funko-Pop-Star-Wars-Revitalized/dp/B08HN9R1RQ/ref=sr_1_2?crid=1RZIB4CD8QA2Q&keywords=darth+palpatine+funko+pop&qid=1646039091&sprefix=darth+palpatin+funko+pop%2Caps%2C118&sr=8-2">Emperor Palpatine</a>
    </div>
</div>

<div class="dropdown">
    <input src="/static/assets/LGcreatetask/lightsidebutton.png" alt="none" type="image" onclick="myFunction1()" class="dropbtn">
    <div id="myDropdown1" class="dropdown-content">
        <a href="https://www.amazon.com/Funko-Pop-Star-Wars-Protector/dp/B07GR74QY2/ref=sr_1_3?crid=2SOS0I1JN9INB&keywords=obi+wan+funko+pop&qid=1646039118&sprefix=obi+wan+funko+pop%2Caps%2C123&sr=8-3">Obi-Wan Kenobi</a>
        <a href="https://www.amazon.com/Funko-Pop-Star-Wars-Training/dp/B07XH4GN2K/ref=sr_1_2?crid=1GNGHA92RFD51&keywords=Luke+funko+pop&qid=1646039144&sprefix=luke+funko+pop%2Caps%2C132&sr=8-2">Luke Skywalker</a>
        <a href="https://www.amazon.com/Funko-Pop-Star-Wars-Collectible/dp/B07DFDK25L/ref=sr_1_2?crid=2TJPZVI5OS4ZM&keywords=Yoda+funko+pop&qid=1646039177&sprefix=yoda+funko+pop%2Caps%2C125&sr=8-2">Yoda</a>
    </div>
</div>

```
#### ii. The second program code segment must show the data in the same list being used, such as creating new data from the existing data or accessing multiple elements in the list, as part of fulfilling the program’s purpose
```
<script>
    /* When the user clicks on the button,
    toggle between hiding and showing the dropdown content */
    function myFunction() {
        document.getElementById("myDropdown").classList.toggle("show");
    }

    function myFunction1() {
        document.getElementById("myDropdown1").classList.toggle("show");
    }

    function myFunction2() {
        document.getElementById("myDropdown2").classList.toggle("show");
    }

    function myFunction3() {
        document.getElementById("myDropdown3").classList.toggle("show");
    }
```
#### iii. Identifies the name of the list being used in this response
"topic"
#### iv. Describes what the data contained in the list represent in your program
The data contained in the list are image file names and directory to different html pages
#### v. Explains how the selected list manages complexity in your program code by explaining why your program code could not be written, or how it would be written differently, if you did not use the list
The list manages complexity in my program by making iteration possible. Without the list I would have to list out each image url and app route in the html file itself and add css to each of them, but with the list I can just loop the image url and app routes I want in my html with a few lines of code.

### 3c. Capture and paste two program code segments you developed during the administration of this task that contain a student-developed procedure that implements an algorithm used in your program and a call to that procedure.
#### i. The first program code segment must be a student-developed procedure that
- [ ] Defines the procedure’s name and return type (if necessary) 
- [ ] Contains and uses one or more parameters that have an effect on the functionality of the procedure
- [ ] Implements an algorithm that includes sequencing, selection, and iteration
#### ii. The second program code segment must show where your student-developed procedure is being called in your program
#### iii. Describes in general what the identified procedure does and how it contributes to the overall functionality of the program
#### iv.  Explains in detailed steps how the algorithm implemented in the identified procedure works. Your explanation must be detailed enough for someone else to recreate it.

### 3d. Provide a written response that does all three of the following:
#### i. Describes two calls to the procedure identified in written response 3c. Each call must pass a different argument(s) that causes a different segment of code in the algorithm to execute.
First call: 
Second call: 
#### ii. Describes what condition(s) is being tested by each call to the procedure
Condition(s) tested by the first call:
Condition(s) tested by the second call:
#### iii. Identifies the result of each call
Result of the first call:
Result of the second call:
