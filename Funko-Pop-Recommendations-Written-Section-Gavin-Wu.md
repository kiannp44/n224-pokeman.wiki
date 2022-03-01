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
