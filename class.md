---
layout: blank
title: Programming for Researchers
css: class
---

# Programming for Researchers

This is the course website for Programming for Researchers. All course updates will be posted here or sent directly to your KU email.

**Instructor:** [Adam An](https://theycallmezeal.me) [aan@ku.edu](mailto:aan@ku.edu), supervised by Lacey Wade [laceywade@ku.edu](mailto:laceywade@ku.edu).

**Credit hours:** 1.

**Time and place:** Thursdays 4-5:30 pm, location TBD.

**Office hours:** Mondays 10-12am and 2-3pm or by appointment. Find me on the fourth floor of Blake Hall.

<details markdown=1>

<summary><strong>Course policies</strong> (click to expand)</summary>

Your grade will consist of the following three components, *weighted equally*:

* Homework
* Final project
* Participation

Graduate students will be graded by Lacey Wade. Undergraduate students will be graded by Adam An.

Homework will be graded for completion and is due before the next class begins. For example, homework from the January 21 class is due before 4pm on January 28. Late work is not accepted without a written excuse.

The final project is graded for completion. Completing the final project entails submitting code and presenting on the last day of class.

Students are expected to attend all classes in person and have a laptop for in-class programming exercises. Participation means coming to class, being prepared with a laptop, speaking in every class, and being respectful and professional. Please email me in advance of any absences. Halfway through the semester, if your in-class participation is at risk of bringing your grade down, I'll let you know.

The grading scheme is below. I may adjust grade thresholds at my discretion. Adjustments will be in your favor; I may lower thresholds but I will not raise them. To earn a passing grade in the class overall, you must earn above 60% on both your homework and your final project individually.

|Grade|Average ≥|
|-|-|
|A|93|
|A-|90|
|B+|87|
|B|83|
|B-|80|
|C+|77|
|C|73|
|C-|70|
|D+|67|
|D|63|
|D-|60|
|F|0|

Use of large language models is allowed if disclosed. However, the homework is designed to be completable by hand, and you'll learn more if you do so.

Collaboration is allowed as long as it is a) disclosed and b) follows the "empty-hand" policy. You are allowed to discuss your work with other students and show others your code. You are not allowed to leave a discussion with code "in hand," including copy-and-pasting other students' code, taking pictures of other students' code, or writing down other students' code.

I will not record lectures but the course notes will capture a portion of class content. Bring your computer for in-class programming exercises.

In the final few weeks of this class, we will take tiny "bites" of topics of student interest. Building expertise in these skills will take more than the three total hours we will spend in this portion of the course. If you want these skills for your research or your resume, I recommend talking to me early. I'll help you make a game plan for how you can continue learning after the class wraps.

The Student Access Center (SAC) coordinates academic accommodations and services for all eligible KU students with disabilities. If you have a disability for which you wish to request accommodations and have not contacted SAC, please do so as soon as possible. They are located in 22 Strong Hall and can be reached at 785-864-4064 (V/TTY). Information about their services can be found at [access.ku.edu](https://access.ku.edu). Please contact me privately in regard to your needs in this course.

</details>

**Course notes:** [Link to course notes Google Doc](https://docs.google.com/document/d/1xjHT3rJARG3zygZ6w9wiLbUAalQ2llY0qHYAi2B6YV8/edit?usp=sharing)

## Schedule and homework

### January 21: Variables, operators, data types, `print()`

Install Python and VSCode. Be able to open a terminal in VSCode and successfully run the command `python -v`. Submit a screenshot of VSCode and write a brief introduction about yourself, your research, and what you want to learn. Later class meetings will cover topics of student interest.

**Song of the week** [divine, immaculate, exclusive sade mix - ackerlady](https://www.youtube.com/watch?v=ml5aNNsmYSg)

### January 28: The command line, conditionals, and `input()`

Think about a set of decisions you make in your daily life and model them using the new techniques from class. Incorporate numbers, strings, and nested conditionals. Submit the Python file.

Homework prompts are vague on purpose. You'll have to make decisions about how a useful program should behave, and there is no "one solution."

**Song of the week** [If - Janet Jackson (Kaytranada Remix)](https://www.youtube.com/watch?v=WERGtxSU-Ww)

### February 4: Lists and loops

Write a bunch of mini-programs that can do the following, using comments and print statements to clearly communicate to the reader what parts of your code do what.

|task|example input|example output|
|-|-|-|
|find the sum, average, minimum, and maximum of a list of numbers|[1, 5, 9]|sum: 15; average: 5; minimum: 1; maximum: 9|
|find how many times the string "hi" appears in a list of strings|["hi", "bye", "bye", "hi", "bye"]|2|
|pull out out every other element of a given list|["a", "b", "c", "d", "e"]|["a", "c", "e"]|
|pull out just the elements greater than 5|[1, 6, 9, 3, 10, 2]|[6, 9, 10]|
|square every element|[1, 5, 3]|[1, 25, 9]|
|remove duplicates, preserving original order|[1, 3, 2, 2, 3, 1, 4]|[1, 3, 2, 4]|
|reverse|[1, 2, 3, 4]|[4, 3, 2, 1]|
|move the zeroes to the right, otherwise preserving original order|[1, 0, 2, 0, 3, 4]|[1, 2, 3, 4, 0, 0]|
|find the elements common to two lists|[1, 2, 3, 4] and [1, 4, 9, 16]|[1, 4]|
|turn a 2D list into a 1D list|[ [1, 2, 3], [4, 5, 6], [], [7, 8, 9] ]|[1, 2, 3, 4, 5, 6, 7, 8, 9]
|find the sublist in a 2D list that has the highest sum|[ [1, 1, 1], [], [200, 300] ]|[200, 300]|

Some of these can be accomplished in a single line of code. If you are up for some exploration, see what you can discover by searching online.

Python gives you built-in ways to do some of these tasks. If so, see if you can do them manually.

It may be easier or harder to do some of these tasks "in place" (modifying the original array) or by creating a new list stored in a new variable. If you figure out how to do a task one way, try modifying your code to do it the other way.

Start thinking about "weird inputs." After you write your code, can you find inputs it doesn't work with? Does your code work if the input is the empty list, []?

**Song of the week** [Starting From Zero - Justice, Michael McDonald](https://www.youtube.com/watch?v=ez0R0BYrtTw)

### February 18: "Job day": Industry norms, documentation, learning to learn

By today at the latest I will have released a complete plan for the last three meetings of the semester.

Make a Python version of [Wordle](https://hellowordl.net/). Submit the Python file. Also submit three or so ideas for your final project.

**Song of the week** [I Quit - Ordinary Peoples](https://www.youtube.com/watch?v=Hzo2pvm_va4)

### March 4 or 11: File input/output, csv, command-line arguments

Write a script that takes in a `.txt` file, sorts the lines alphabetically, capitalizes each line, and puts the results in a new `.txt` file. Allow the names of the input and output files to be specified via command-line arguments, and provide a default output file name if none is provided. Then modify your script to work with `.csv` files as well. Submit the Python file and two files, one `.txt` and one `.csv`, that work with your Python script.

**Song of the week** [Get Outta My Dreams, Get Into My Car - Billy Ocean](https://www.youtube.com/watch?v=hwyEKVlGLb8)

### March 18: Dictionaries and functions

Make a Python version of an ATM. Allow users to create accounts, sign in and out of accounts, and deposit and withdraw money. Come up with two or three new features and implement them. Hint: use a dictionary to associate account names with account balances.

Think carefully about things a user should *not* be allowed to do, like withdraw more money than they have, and test your program rigorously to ensure these can't happen. Look for chances to put reused code in functions. 

This is our homework grand finale. You'll have to synthesize all the fundamentals. You got this!

**Song of the week** [Hysteria - Def Leppard](https://www.youtube.com/watch?v=hwyEKVlGLb8)

### March 25: Git

Install git and make a GitHub or GitLab account. Create a repository and push several commits to it. Submit a link to your repository. Make sure it's public. If you can open an incognito tab and view your repository, you're good to go.

Begin working on your final project.

**Song of the week** [Pelvis Pusher - Vintage Trouble](https://www.youtube.com/watch?v=ZMCutWGTHSU)

### Looking ahead: Topics of student interest

There will be three more class sessions: April 8, April 15, and {April 22 or 29}. Keep working on your final project. At our final class, we'll present our final projects and have a party :)