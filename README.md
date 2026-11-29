# git_project

Git Hands-On Assignment: Build a "Study Notes" Repository
DevOps Training: Git Basics
Objective: Practice configuration, init, staging, committing, inspecting changes, and undoing changes.
Time: 45 to 60 minutes
Submission: Paste your terminal output of git log --oneline and your answers to the questions at the end.

pre-requisite :-
before stating the setup and configuration 
1. create a directory > right click and select open git Bash here
<img width="1917" height="1157" alt="image" src="https://github.com/user-attachments/assets/5baa549e-941a-4f26-a85a-bc11eb0d6e29" />
<img width="848" height="162" alt="image" src="https://github.com/user-attachments/assets/064aef7a-bf3e-45ea-a691-76f2058eb45d" />

Part 1: Setup and Configuration
1.	Configure your identity:
•	git config --global user.name "Your Name"
<img width="734" height="132" alt="image" src="https://github.com/user-attachments/assets/b290e6f0-2193-4c75-ba9c-9702e7b3021e" />
•	git config --global user.email "you@example.com"
<img width="720" height="175" alt="image" src="https://github.com/user-attachments/assets/b0a5d900-12f8-40b8-bb53-e6cbb3d86bc4" />
3.	Verify it with git config --list.
<img width="728" height="370" alt="image" src="https://github.com/user-attachments/assets/b6f7ba40-25ea-4041-8cfc-4093d96a8005" />
5.	Create a folder named my-notes and move into it.
<img width="803" height="175" alt="image" src="https://github.com/user-attachments/assets/3095f44e-9acd-4908-8582-66f838c6ae80" />
7.	Initialize a repository with git init.
<img width="1095" height="137" alt="image" src="https://github.com/user-attachments/assets/c817f241-0388-4a88-a38b-3531effda446" />
<img width="1242" height="267" alt="image" src="https://github.com/user-attachments/assets/86864ac9-80ac-41f5-a720-696729ee62b1" />
9.	Run git status and note what it says.
<img width="875" height="145" alt="image" src="https://github.com/user-attachments/assets/3dc4fb70-2b8c-4bb7-9737-64721a02abe2" />
It is telling that it is on the master branch and no commits yet.

Part 2: First Commits
11.	Create a file README.md with a one-line description of the repo.
12.	Run git status. What state is the file in?
13.	Stage it with git add README.md, then run git status again.
14.	Commit with the message "Add README".
15.	Create two more files, devops-notes.txt and git-notes.txt, with a few lines each.
16.	Stage both using a single git add . and commit with the message "Add devops and git notes".
17.	Run git log and then git log --oneline. Note the difference in output.
Part 3: Understanding Diffs
18.	Edit git-notes.txt and add 3 new lines. Don't stage yet.
19.	Run git diff. What do you see?
20.	Run git diff HEAD. Compare it with the previous output.
21.	Stage the file with git add git-notes.txt.
22.	Run git diff. Is anything shown now? Why or why not?
23.	Run git diff --staged and git diff HEAD. What do you see?
24.	Now edit git-notes.txt again (add 1 more line) without staging it.
25.	Run git diff, git diff --staged and git diff HEAD. Explain what each one shows, since this is the important step.
26.	Stage and commit with the message "Update git notes".
Part 4: Undoing Changes with git restore
27.	Edit devops-notes.txt and write some wrong content, such as "This is a mistake".
28.	Run git status, then discard the change with git restore devops-notes.txt.
29.	Open the file and confirm the change is gone.
30.	Edit README.md and stage it with git add README.md.
31.	Unstage it using git restore --staged README.md. Run git status to confirm the file is modified but no longer staged.
32.	Discard the edit as well with git restore README.md.
Part 5: Undoing Commits with git reset
33.	Add a new line to README.md, then stage and commit it as "Update README".
34.	Add a new line to devops-notes.txt, then stage and commit it as "Update devops notes".
35.	Add one more line to devops-notes.txt, then stage and commit it as "Update devops notes again".
36.	Run git log --oneline. You should see 3 new commits.
37.	Soft reset: run git reset --soft HEAD~1. Check git status and git log --oneline. Where did the last change to devops-notes.txt go?
38.	Commit it again as "Redo devops notes update".
39.	Mixed reset: run git reset HEAD~1. Check git status. Where is the change to devops-notes.txt now?
40.	Stage and commit it again.
41.	Hard reset: run git reset --hard HEAD~1. Check git status, git log --oneline, and open devops-notes.txt to see whether the last line you added is still there.
Questions to Answer
1.	What is the difference between the working directory, the staging area, and the repository?
2.	What is the difference between git diff, git diff --staged, and git diff HEAD?
3.	What is the difference between git restore <file> and git restore --staged <file>?
4.	Explain the difference between git reset --soft, --mixed and --hard. Which one is dangerous, and why?
5.	Why do we run git status so often?
Bonus Challenge
•	Create a file called secret.txt, commit it by mistake, and then remove that commit completely using git reset --hard.
•	Make 5 commits with meaningful messages and show them with git log --oneline.
Grading Suggestion
•	Parts 1 and 2: 20%
•	Part 3: 25%
•	Parts 4 and 5: 35%
•	Questions: 15%
•	Bonus: 5%
