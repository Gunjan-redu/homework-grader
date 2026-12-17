# Homework Grader

Blog post: [I built an AI grader for my students' homework. Here's what it taught me.](https://dev.to/gunjan-redu/i-built-an-ai-grader-for-my-students-homework-heres-what-it-taught-me-5e1i)


An AI agent that grades kids' Python homework, runs their code, reads the assignment and rubric, gives encouraging feedback and applies my personal beliefs and values. I have been a coding teacher for several years now, I have been teaching kids starting from age 6.

In my journey, I have learned being kind, sympathetic and patient with a learner is the best way to teach them. To teach kids you need not have as much subject matter knowledge as much patience and encouragement is required. I encourage all the kids who try writing the code, because it can be quite intimidating for a beginner to write the code (especially because I remember how much time it took for me to learn it, even though I was much older and in college).

This agent is built around the same philosophy. It encourages students for trying to solve the problem, while also finding the gaps in their knowledge and gently showing them how to correct their mistakes.

## How it works

This Homework grader works with help of the Claude API. I have given it a system prompt that tells it to be an encouraging teacher for kids. I have also created three tools for it: read_assignment, get_rubric and run_code. These tools allow Claude to read the assignment document, the rubric to judge the assignment, and submissions by the students.

Claude has access to all three tools and decides which tools to call and when. A typical sequence I observed was that Claude first asked to use the read_assignment tool. We ran this tool and gave the read assignment to Claude. Next, it asked to use get_rubric to read the rubric, and again we ran the requested tool and gave Claude the read rubric. Then, it asked to use the run_code tool. The run_code tool starts a subprocess that runs the code submitted by the student. We store the output and errors of this subprocess and give them back to Claude.

Claude can decide to use tools again based on the results it receives. At the end, it grades the submission, gives the student some words of encouragement and explains how to fix their mistakes.


```text
student's code --> claude --> read_assignment tool
                         --> get_rubric tool
                         --> run_code tool --> runs the code as a subprocess
                         --> results and errors given back to claude
                         --> claude decides whether it needs more tools
                         --> finally claude gives the response
                                      ^                    |
                                      |____________________|
                                           more tools?
```



## What makes it interesting (the findings)


- 8 fixture submissions across 3 assignments: the agent's grades matched my own rubric arithmetic 8/8 (and held across a full system-prompt change).

- In one of the assignments, students are instructed to write an if/else condition. To check that each submission is producing the correct result of both if and else cases, it voluntarily decided to run the code twice. It intentionally put 2 different values so both cases could be tested.

- Even though I created tools to read the assignment and rubric, initially I didn't set up a way to read the code file submitted by the student. Claude started using its own code to open the submission files. That revealed a security lesson to me, so I had to set up the code to read the student submission.

- I tried to keep my rubric really tight. I wrote down how many points should be awarded for each task a student does correctly. But I also noticed Claude used its own deduction and logic in the scenario where the rubric I provided wouldn't have been helpful. It even flagged the gap and asked for a ruling in the verdict itself: "If your teacher prefers partial credit..." it explained that the score could be higher depending on how I wanted to award the marks.


## Teaching Values

- Acknowledge the effort students put into attempting an assignment.
- Make feedback supportive, patient, and encouraging.
- I have written my values for grading as a system prompt- `You are a kind, encouraging coding teacher
grading a kid's python homework`. It means everytime Claude gets a request
to grade a submission it also gets all the values I want to keep in ,while grading the assignment.
- I saw it giving constructive feedback to the students:-
  - "Every programmer forgets quotes sometimes."
  - The fill-in-the-blank hint Claude gave for the else condition.

## Rubric philosophy


- Each assignment has its own rubric. 
- Focuses more on the conceptual understanding displayed by the students, even if they commit
small mistakes. A kid who forgot the quotes still got 4/10, and a kid who forgot int() got 6/10, because their logic was credited from the source code


## Run it locally

```bash
git clone https://github.com/Gunjan-redu/homework-grader.git
cd homework-grader
python -m venv venv
venv\Scripts\activate        
pip install -r requirements.txt

```

Copy .env.example to .env and fill in your own Anthropic key:
```bash
ANTHROPIC_API_KEY=your_key_here
```

Run it by passing the assignment name and the submission file:
```bash
python main.py 01_greeting perfect.py
```

## What I learned


- This Project required running a kid's code as a separate Python process with a 5-second timeout, so a crash or an infinite loop can't take down the grader itself. And a subprcess
helped me with that. It was my first time learning about subprocess in python.

- Agent vs. Pipeline: In Project 3, my code controlled every step of the workflow. In this project, Claude decides which tool to call and when. That shift from a predefined sequence to an AI-driven workflow was one of the biggest concepts I had to understand.

- Tool Results Are Text: Tools communicate their results back to Claude as text. They don't pass Python objects directly to the model. This helped me understand why tool outputs need to be readable and why messages like TIMEOUT and ERROR: no assignment named... need to be returned explicitly.

- The Rubric Is the Real Code: I learned that an AI grader is only as consistent as the instructions it receives. Vague rubric criteria lead to inconsistent grading and leave room for Claude to improvise. Making the rubric precise was what finally made the grading results consistent.

- Designing Narrow Tools: When Claude used run_code to read the student's submission file, I realised that tools should have clearly defined responsibilities. Each tool should do one specific thing, while my application should control important decisions like which file paths are accessible.

- Understanding Tool Schemas: I learned how tool schemas define what an LLM can pass to a function. Even small mistakes, such as including a key in required that doesn't exist in properties, can cause API validation errors. Getting these details right is essential for reliable tool calling.
