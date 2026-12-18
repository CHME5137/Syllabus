# Topics and dates for 2026

Tuesdays and Fridays, 9:50 – 11:30am, Behrakis Room 307.

> **This schedule is tentative and will change.**
> Topics past the next week or so are only a plan: what we cover
> and when depends on how fast we go, what you're interested in, and how the
> projects develop. Expect topics to move, split, merge, or get dropped. The
> dates and the no-class days are fixed; everything attached to them is not.
> This page is the live version — check it rather than a copy you downloaded.

Each assignment on Canvas says whether and how you may use AI on it;
see [Use of AI](README.md#use-of-ai) in the syllabus for what the labels mean.

Fall 2026 classes run Wednesday September 9 to Sunday December 20.
Neither Indigenous Peoples Day (Monday October 12) nor Veterans Day
(Wednesday November 11) falls on a class day this year, so the only
cancellation is the Friday of fall break. That leaves 28 meetings.

## Lecture 1 - Friday September 11
* Introduction
* Meeting each other
* What we hope to learn, what we expect to cover
* Why modeling?
  - discovery (choose better experiments [sensitivity and uncertainty analyses]; do the impossible [ask "what if?"])
  - design (predict and simulate)

## Assignment: Accounts and software setup
Register for and install GitHub, VS Code, Claude and Miniconda, then log in to Explorer. Due Friday September 18. [On Canvas](https://northeastern.instructure.com/courses/259534/assignments/3500413).

## Lecture 2 - Tuesday September 15

Simple Python.
* Python basics
  - types (int, float, str)
  - lists, arrays
  - loops
  - functions
* Jupyter notebook
* VSCode
* CodingBat Python practice

## Assignment: Book Reviews
Ten resources, and which is best for you. Partially due Friday September 18 (at least the six required). Finally due Tuesday September 22. [On Canvas](https://northeastern.instructure.com/courses/259534/assignments/3496809).

## Lecture 3 - Friday September 18
* Differential equations
  - concept
  - discretization
  - Simple Euler method
* Convergence

## Lecture 4 - Tuesday September 22
* Book Reviews
* Managing your Python environment
  - why not to install into the global environment
  - `venv`, `pip`, `conda`; `requirements.txt` and `environment.yml`
  - Jupyter kernels, and why `pip install` and your notebook can disagree
  - `module load` on the Explorer cluster
  - https://softwaredevengresearch.github.io/software-development-research/managing-environment.html


## Assignment: Adams Bashforth
Implement 2-step Adams–Bashforth in Python, and find out when it goes unstable. Due Friday October 2. [On Canvas](https://northeastern.instructure.com/courses/259534/assignments/3496808).

## Lecture 5 - Friday September 25
* 2-Step Adams Bashforth
  - https://en.wikipedia.org/wiki/Linear_multistep_method#Two-step_Adams–Bashforth
* Convergence
  - order of convergence
  - required accuracy
* Bash
  - `$PATH`, `which`, `source`, and what `module load` and `activate` actually do
  - https://www.w3schools.com/bash/index.php

## Assignment: Unix tutorial, parts A–C
Work through an Explorer edition of the Surrey *UNIX Tutorial for Beginners*; each part ends in a short quiz. Part A due Friday October 2, part B Tuesday October 6, part C Tuesday October 13. [On Canvas](https://northeastern.instructure.com/courses/259534/modules/1925166).

## Assignment: Git Parable
Read the git parable, take some notes. Due Tuesday September 29. [On Canvas](https://northeastern.instructure.com/courses/259534/assignments/3496813).

## Lecture 6 - Tuesday September 29
* Git
  - Parable and discussion
  - Some demo

## Assignment: Git and GitHub
Make a git commit, and pull request, https://github.com/CHME5137/github-assignment. Due Tuesday October 6. [On Canvas](https://northeastern.instructure.com/courses/259534/assignments/3496814).

## Lecture 7 - Friday October 2

* Project ideas
  - inputs, black box, outputs
  - brainstorm: lots of one-slide ideas, in a shared deck
* GitHub lab: fork, clone, branch, commit, push, pull request, and merge conflicts

## Lecture 8 - Tuesday October 6

* GitHub assignment: reviewing and merging pull requests, and merge conflicts
* Differential Equations, using SciPy's solve_ivp
  - required accuracy: `rtol` and `atol`
  - stiff problems: `method=`
  - rabbits and foxes, as a coupled system (homework)

## Assignment: Rabbits and foxes with solve_ivp
Rabbits and foxes again, with SciPy's `solve_ivp`: events, tolerances and methods. In your fork of https://github.com/CHME5137/differential-equations. Due Tuesday October 13. [On Canvas](https://northeastern.instructure.com/courses/259534/assignments/3520567).

## Assignment: LearnGitBranching
Learn git branching at https://learngitbranching.js.org/. Due Friday October 9. [On Canvas](https://northeastern.instructure.com/courses/259534/assignments/3496815).

## Lecture 9 - Friday October 9
* Project planning - slide summaries.
  Before class, add one fuller idea slide to the deck from Lecture 7.
* Jupyter notebooks in git: what goes wrong, and habits that help
  (read [notebooks-and-git.md](https://github.com/CHME5137/github-assignment/blob/main/notebooks-and-git.md) first)
* Jupytext: pair each notebook with a `.py` script,
  for clean diffs and merges, and to run a notebook as a batch job
* Explorer cluster: batch jobs
  (the rest of Explorer was covered in Lectures 2–4)

## Lecture 10 - Tuesday October 13
* Kinetic Monte Carlo
  - how the rejection-free algorithm works

## Assignment: Kinetic Monte Carlo
Rabbits and foxes as individual animals: when the foxes peak a second time, how much that varies, and how often they die out. Due Tuesday October 20. [On Canvas](https://northeastern.instructure.com/courses/259534/assignments/3523307).

## Assignment: Debugging reading
Read assigned chapter of Debugging book. Due Friday October 16. [On Canvas](https://northeastern.instructure.com/courses/259534/assignments/3496811).

## Lecture 11 - Friday October 16
* Project proposals: what's expected, and questions (first 15 minutes)
* Debugging

## Lecture 12 - Tuesday October 20
* Probability
* Bayes' theorem
* Regression
  - Linear regression (`scipy.stats.linregress`)
  - Nonlinear regression (`scipy.optimize.curve_fit`)

## Assignment: Regression
Fit the kinetics and thermochemistry of a reversible reaction to batch-reactor data, look at the residuals, and say how far to trust the error bars. In your fork of https://github.com/CHME5137/parameter-estimation. Due Tuesday November 10. [On Canvas](https://northeastern.instructure.com/courses/259534/assignments/3538019).

## Lecture 13 - Friday October 23
* Project teams announced; teams meet (first 25 minutes)
* Regression, continued
  - uncertainty in fitted parameters
  - Polynomial regression
  - Regression with uncertain x values (eg. `scipy.odr`)
* Bayesian parameter estimation
  - priors, likelihoods and posteriors
  - sampling the posterior with Markov chain Monte Carlo

## Assignment: Project Proposal
Individual: a short proposal for your favorite idea from the project ideas deck. Teams are formed from these. Due Wednesday November 4, 11:59pm. [On Canvas](https://northeastern.instructure.com/courses/259534/assignments/3496817).

## Assignment: AI literature search
Use AI research tools on your project's literature, check what they give you, and report what worked. Due with the proposal, Wednesday November 4, 11:59pm, as a separate submission. [On Canvas](https://northeastern.instructure.com/courses/259534/assignments/3496810).

## Assignment: Bayesian parameter estimation
The same reaction data again, now with a posterior: compare its credible intervals with the regression's confidence intervals. NOT YET POSTED.

## Lecture 14 - Tuesday October 27
* PDEs and BVPs
  - method of lines

## Assignment: PDEs
Transient diffusion into a rod, by the method of lines. NOT YET POSTED.

## Lecture 15 - Friday October 30
* Sensitivity analysis
  - local and global
  - Morris and Sobol methods, with SALib

## Assignment: Sensitivity analysis
Compare local, Morris and Sobol sensitivity analyses of a cooled continuous stirred-tank reactor, with SALib. In your fork of https://github.com/CHME5137/sensitivity-analysis. Due Tuesday December 1, 8am. [On Canvas](https://northeastern.instructure.com/courses/259534/assignments/3553098).

## Lecture 16 - Tuesday November 3
Putting it together: two worked examples.
* Submarine example
   - with sensitivity analysis

## Lecture 17 - Friday November 6
* Team plans: a short pitch from each team, and feedback

## Lecture 18 - Tuesday November 10
Prof West at AIChE Annual Meeting (November 8-12, Minneapolis).
No class.

## Lecture 19 - Friday November 13
* Population balance models

## Assignment: Population balances
Run a sectional population-balance solver, change its aggregation kernel, and check it against the analytical solution. NOT YET POSTED.

## Lecture 20 - Tuesday November 17
* Cantera

## Lecture 21 - Friday November 20
* Project teams formed
* The project milestones, and the smallest model that could work
* Working on one repository as a team
* Team work session

## Assignment: Project milestone 0: team repository and plan
A team GitHub repository with everyone in it, and a one-page plan in its README that merges your proposals. Each of you submits the repository link. Due Tuesday November 24, 11:59pm. [On Canvas](https://northeastern.instructure.com/courses/259534/assignments/3523309).

## Lecture 22 - Tuesday November 24
* LaTeX, on Overleaf: setting up the report
* Work on projects. With help.

## Assignment: Project milestone 1
Your model's skeleton runs, it's in the team repository, and everyone on the team has committed to it. Due Tuesday December 1, start of class. [On Canvas](https://northeastern.instructure.com/courses/259534/assignments/3553214).

## Fall Break - Friday November 27

No class. (Fall break runs November 25-29; classes resume Monday November 30.)

## Lecture 23 - Tuesday December 1

* Project progress updates: three minutes per team, showing Milestone 1 running
* Machine learning, the concepts: overfitting, regularisation, model families, evaluating classifiers, and when not to use it

## Lecture 24 - Friday December 4

* Work on projects. With help.

## Assignment: Project milestone 2
First results and a sensitivity analysis on your own model, written into your report's LaTeX skeleton on Overleaf. Due Tuesday December 8, start of class. [On Canvas](https://northeastern.instructure.com/courses/259534/assignments/3553215).

## Lecture 25 - Tuesday December 8

* Data analysis and machine learning for real: pandas and scikit-learn on a real process dataset

## Assignment: Project Presentation
Project presentation, in class on Friday December 11. [On Canvas](https://northeastern.instructure.com/courses/259534/assignments/3496816).

## Lecture 26 - Friday December 11

* Project presentations

## Lecture 27 - Tuesday December 15

* To be decided

## Assignment: Final Project
Final project report, and the link to its GitHub repository. Due Thursday December 17, 11:59pm, the night before the last lecture. [On Canvas](https://northeastern.instructure.com/courses/259534/assignments/3496812).

## Lecture 28 - Friday December 18

* The last class: the course on one page, a quiz show with questions you write, and pizza.

## Assignment: Course objectives survey
For each course objective, where you started and where you are now. Assesses the course, not you; ungraded. Started in class. Due Sunday December 20, 11:59pm. [On Canvas](https://northeastern.instructure.com/courses/259534/assignments/3591648).

## Assignment: Evidence of learning
Show, with links to your own work, what you can now do for up to five of the course objectives. Bonus points only: it can raise your grade but not lower it. Due Sunday December 20, 11:59pm. [On Canvas](https://northeastern.instructure.com/courses/259534/assignments/3591649).


### Homeworks
This is a list of possible homework assignments that we might pick from.
Nothing here is assigned until it's announced in class. Ticked ones have been assigned.

- [x] Bash (the Unix tutorial, in three parts)
- [x] Book reviews
- [ ] Rabbits and foxes diffusing
- [ ] CodingBat Python practice
- [x] ODE methods and convergence (Adams–Bashforth, in place of Runge-Kutta RK4)
- [x] Rabbits and foxes with `solve_ivp`
- [ ] Flesh out a project (team plan)
- [ ] Improve a project outline
- [x] Kinetic Monte Carlo
- [ ] Regression
- [ ] Bayesian parameter estimation
- [x] Git and github (the parable, a pull request, LearnGitBranching)
- [x] Explorer (the Unix tutorial is on Explorer)
- [x] Debugging reading
- [ ] PDEs
- [x] Sensitivity
- [ ] Population balances
- [ ] Cantera
- [ ] LaTeX (report skeleton, in Milestone 2)

### Topics
This is not a manifesto or contract, but a reminder list of things it would be cool to cover. i.e. it's too long and we won't cover them all. Ticked ones have been covered.

- [x] Python
- [x] CodingBat
- [x] Convergence
- [x] ODEs
  - [x] Simple Euler
  - [x] RK4 (briefly; Adams–Bashforth in depth)
  - [x] SciPy
- [x] Kinetic Monte Carlo
  - [ ] Code optimization
- [ ] PDEs
- [x] Debugging
- [x] Regression
- [ ] Bayesian Parameter Estimation
- [x] Bash
- [x] Explorer cluster
- [x] Python environments
- [x] Git and GitHub
- [x] Jupyter notebooks in git, and Jupytext
- [ ] LaTeX
- [x] Population Balance Modeling
- [x] Sensitivity Analysis
- [x] Cantera
- [ ] Pandas (polyethylene?)
- [ ] Machine Learning
- [x] VSCode
- [ ] Programming with LLMs and coding agents

## Other resources

The 2025 schedule is at https://github.com/CHME5137/Syllabus/blob/main/schedule2025.md

- Co-Pilot
  - https://github.com/microsoft/Mastering-GitHub-Copilot-for-Paired-Programming/tree/main/Getting-Started-with-GitHub-Copilot
