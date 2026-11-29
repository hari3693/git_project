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
<img width="901" height="235" alt="image" src="https://github.com/user-attachments/assets/6b7cec58-1b74-495e-9eca-473856add493" />
12.	Run git status. What state is the file in?
<img width="885" height="256" alt="image" src="https://github.com/user-attachments/assets/fc819271-726e-4ee8-bc07-f6fcf3cff5f7" />
13.	Stage it with git add README.md, then run git status again.
<img width="921" height="307" alt="image" src="https://github.com/user-attachments/assets/f9ca148e-ae74-4806-9b86-763fad97b4f3" />
14.	Commit with the message "Add README".
<img width="887" height="252" alt="image" src="https://github.com/user-attachments/assets/fa1b0d31-3c0d-4d57-ad11-c242c0f19ee8" />
15.	Create two more files, devops-notes.txt and git-notes.txt, with a few lines each.
<img width="881" height="155" alt="image" src="https://github.com/user-attachments/assets/c67f258d-ad15-4e1c-8175-610cfb8fef78" />
16.	Stage both using a single git add . and commit with the message "Add devops and git notes".
<img width="985" height="345" alt="image" src="https://github.com/user-attachments/assets/950640e2-4e6d-4d6e-94d9-5547255c7a4a" />
17.	Run git log and then git log --oneline. Note the difference in output.
<img width="885" height="422" alt="image" src="https://github.com/user-attachments/assets/a5948f8c-262f-476d-a6e5-8ae36f733446" />
Difference is in git log - it shows the info of author name, Date and Time, commit id and commit message.
                 git log --online - it shows the info of commit id and commit message
                 
Part 3: Understanding Diffs
18.	Edit git-notes.txt and add 3 new lines. Don't stage yet.
<img width="893" height="272" alt="image" src="https://github.com/user-attachments/assets/8bdbe271-40fd-4439-a337-091f0867804c" />
19.	Run git diff. What do you see?
<img width="966" height="1012" alt="image" src="https://github.com/user-attachments/assets/bde67ae1-4864-4d3f-af39-01e423e89011" />
Difference - we can see that it shows the content of working directory and staging area
20.	Run git diff HEAD. Compare it with the previous output.
<img width="981" height="1150" alt="image" src="https://github.com/user-attachments/assets/655d197d-8b24-42ba-9f9e-2e0ba93e06c5" />
git diff: Working directory vs. Staging area (only unstaged changes)
git diff HEAD: Working directory vs. Last commit (HEAD) (both staged and unstaged changes combined)
21.	Stage the file with git add git-notes.txt.
<img width="957" height="192" alt="image" src="https://github.com/user-attachments/assets/fd322084-443c-4619-8f9e-fa74ced18a42" />
note - The file is in staging area.
22.	Run git diff. Is anything shown now? Why or why not?
<img width="880" height="101" alt="image" src="https://github.com/user-attachments/assets/3e4eddd0-7eaa-4095-8669-9050f7d7735a" />
git diff is showing nothing because you just ran git add git-notes.txt, which staged your remaining edits (new line 1 and new line 2).   Now your working directory and staging area match again—both contain all five added lines (Line 1 through Line 3 and new line 1 through new line 2). Since git diff only compares working directory vs. staging area, there are no unstaged differences left to display.

23.	Run git diff --staged and git diff HEAD. What do you see?
<img width="911" height="331" alt="image" src="https://github.com/user-attachments/assets/10357c84-78d3-4da6-b6fd-c63f479e767d" />
`git diff --staged` (which is an alias for `git diff --cached`) compares your **staging area** against your **local repository (`HEAD`, the latest commit)**.

In your screenshot, after you ran `git add git-notes.txt`, all five added lines (`Line 1`, `Line 2`, `Line 3`, `new line 1`, and `new line 2`) were placed into the staging area. Because your last commit (`HEAD`) doesn't have any of those five lines yet, `git diff --staged` shows all five of them as additions (`+`)—meaning **these are the exact changes that will be recorded if you run `git commit` right now**.

### Quick recap of what you're seeing here

* **Staging area vs. Local repo (`HEAD`)**: `git diff --staged` shows all 5 added lines because they are staged and not yet committed.


* **Working directory vs. Staging area**: `git diff` shows nothing because `git add git-notes.txt` brought the working directory and staging area into sync.



Once you run `git commit`, those staged changes become part of `HEAD`, so `git diff --staged` will show nothing too.
<img width="889" height="325" alt="image" src="https://github.com/user-attachments/assets/3249548d-8cbd-48b0-a1e2-1fd11a62c2e3" />
Here, `git diff HEAD` is comparing your **working directory** directly against your **local repository (`HEAD`, your latest commit)**.

Because you already staged all five added lines (`Line 1`, `Line 2`, `Line 3`, `new line 1`, and `new line 2`) with `git add git-notes.txt`, your working directory and staging area currently match. That means:

* **`git diff`** shows nothing (working directory = staging area).


* **`git diff --staged`** shows all 5 added lines (staging area vs. `HEAD`).


* **`git diff HEAD`** also shows all 5 added lines (working directory vs. `HEAD`).



Right now, `git diff HEAD` and `git diff --staged` look identical because all of your uncommitted changes are staged. The difference between them only becomes visible when you have **both** staged and unstaged changes at the same time—for example, if you edit `git-notes.txt` again without running `git add` afterward, `git diff --staged` would show only what's staged, while `git diff HEAD` would show both the staged and the new unstaged edits together.

25.	Now edit git-notes.txt again (add 1 more line) without staging it.
<img width="890" height="526" alt="image" src="https://github.com/user-attachments/assets/2f95f777-cbd9-4ffd-8ebf-a64e1899116c" />
27.	Run git diff, git diff --staged and git diff HEAD. Explain what each one shows, since this is the important step.
<img width="1925" height="1147" alt="image" src="https://github.com/user-attachments/assets/771fa735-8f87-40b8-ae1f-dba217da3da6" />
<img width="966" height="1147" alt="image" src="https://github.com/user-attachments/assets/df2b3739-0659-42f4-a173-83b553080633" />
In these screenshots, `git-notes.txt` is split across all three Git areas at once:

* **Last commit (`HEAD`)**: Has only the original text (`This file contains the details about the git file`).


* **Staging area (index)**: Has `Line 1` through `Line 3` plus `new line 1` and `new line 2` (staged earlier).


* **Working directory (`git-notes.txt` on disk)**: Has all of the above **plus** `extra line 1` and `extra line 2` added in `vi`.



---

### What each command shows right here

* **`git diff` (Working directory vs. Staging area)**: Shows **only `+extra line 1` and `+extra line 2**`, because those are the only changes made since the last `git add`.


* **`git diff --staged` (Staging area vs. `HEAD`)**: Shows **`+Line 1`, `+Line 2`, `+Line 3`, `+new line 1`, and `+new line 2**`—the exact changes staged for the next commit, without `extra line 1` or `extra line 2`.


* **`git diff HEAD` (Working directory vs. `HEAD`)**: Shows **all seven added lines** (`Line 1`–`Line 3`, `new line 1`–`new line 2`, and `extra line 1`–`extra line 2`), combining both staged and unstaged changes against your last commit.



---

### Summary Table

| Command | Compares | What You See in This Screenshot |
| --- | --- | --- |
| `git diff` | Working directory vs. Staging area | Only unstaged edits (`+extra line 1`, `+extra line 2`)

 |
| `git diff --staged` | Staging area vs. Local repo (`HEAD`) | Only staged edits (`+Line 1`–`3`, `+new line 1`–`2`)

 |
| `git diff HEAD` | Working directory vs. Local repo (`HEAD`) | All edits since last commit (`+Line 1`–`3`, `+new line 1`–`2`, `+extra line 1`–`2`)

 |
29.	Stage and commit with the message "Update git notes".
<img width="964" height="672" alt="image" src="https://github.com/user-attachments/assets/212f353a-d894-4069-a21e-9a2b40b8898b" />

Part 4: Undoing Changes with git restore
31.	Edit devops-notes.txt and write some wrong content, such as "This is a mistake".
<img width="880" height="265" alt="image" src="https://github.com/user-attachments/assets/625b0222-6b1a-4725-ac9a-b2a88569b126" />
32.	Run git status, then discard the change with git restore devops-notes.txt.
<img width="892" height="272" alt="image" src="https://github.com/user-attachments/assets/e79c578d-002e-4197-a216-6052b700c079" />
33.	Open the file and confirm the change is gone.
<img width="891" height="420" alt="image" src="https://github.com/user-attachments/assets/586fe533-e885-447b-8499-a3510094e5f6" />
34.	Edit README.md and stage it with git add README.md.
<img width="944" height="410" alt="image" src="https://github.com/user-attachments/assets/9cf583de-ae4b-424f-ab2c-3ced2d688fd1" />
35.	Unstage it using git restore --staged README.md. Run git status to confirm the file is modified but no longer staged.
<img width="955" height="687" alt="image" src="https://github.com/user-attachments/assets/1269950b-3b24-4fba-aa28-aa2182c258d8" />
note - the stage is changed from stagged area to working directory area but the content of the file remains unchanged.
36.	Discard the edit as well with git restore README.md.
<img width="885" height="272" alt="image" src="https://github.com/user-attachments/assets/07192d93-6fc6-4c8a-88c6-ac35c0c22728" />
note - the last line(now running the part - 4
Undoing changes with git restore) that was added is removed now.
Part 5: Undoing Commits with git reset
37.	Add a new line to README.md, then stage and commit it as "Update README".
38.	Add a new line to devops-notes.txt, then stage and commit it as "Update devops notes".
39.	Add one more line to devops-notes.txt, then stage and commit it as "Update devops notes again".
40.	Run git log --oneline. You should see 3 new commits.
41.	Soft reset: run git reset --soft HEAD~1. Check git status and git log --oneline. Where did the last change to devops-notes.txt go?
42.	Commit it again as "Redo devops notes update".
43.	Mixed reset: run git reset HEAD~1. Check git status. Where is the change to devops-notes.txt now?
44.	Stage and commit it again.
45.	Hard reset: run git reset --hard HEAD~1. Check git status, git log --oneline, and open devops-notes.txt to see whether the last line you added is still there.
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
