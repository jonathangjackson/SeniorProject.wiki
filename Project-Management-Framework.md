Welcome to the Senior Project wiki!

This page is an overview of how we will use GitHub as: an agile development tool, source control tool, bug reporting and documentation tool

# Scrum & Agile
Agile software development is an approach to software development under which requirements and solutions evolve through the collaborative effort of self-organizing and cross-functional teams and their customer(s)/end user(s).

Scrum is used to organize this development process. Scrum has many aspects to it, and they are outlined below. 

## Sprint (_Project_)
A sprint is a period of time, usually a week or 2, where the team commits to finishing a certain amount of work. By the end of the sprint the team will have a collection of work. 

The sprint is organized on a sprint board. For us we will use the Kanban board built into GitHub. This board is organized at the beginning of the sprint and updates through the sprint showing what we need to do, what we are working on and what has been completed.

At the end of a sprint we demo the work done and discuss what we are going to work on the next sprint. 

## Stories (_Issues_)
These are used to breakdown what we want to put into the game by framing them in terms of a user. For us a story will be an issue created in GitHub. Each issue will have a label (Theme) attached to it that represents an aspect of development. Each issue will also have a description outlining what needs to be done. 

### Who is a user?
A user can be any stakeholder related to our project: So, they could be a developer, animator, professor, player. 


### How to format a user story
1. Write the title "As a __ I want to __ in order to __"
2. Assign the Theme
3. Add the description

### Themes (_Labels_)
A theme describes what the user story falls under. Each user story will have a theme attached to it. 
* DEV: These are stories related to development
* ANI: These are stories related to animation 
* MOD: These are stories related to modelling  
* RIG: These are stories related to rigging
* TEX: These are stories related to textures
* TST: These are stories related to testing 
* LHT: These are stories related to lighting
* STR: These are stories related to the story 
* BUG: These are bugs logged during testing 

### Description
Added to each story

**Definition of Done (DoD)**
There is a general checklist to follow to make sure the task is done. 
1. Complete story 
2. Review
3. Merge branch to master
4. Add work to scene/level
5. Add test cases to test story if necessary 

**Notes**
Any notes on the story. Ex. Notes made during backlog refinement, how to find the feature, demo notes. 

### Examples 
A story is used to describe the issue. So, for instance we need to create a main character and that character needs to be modelled, animated and textured. So, we would identify that as a large user story: "As a player I want to be able to have a character so I can play the game." then we would breakdown the larger user story into 3 smaller user stories for each theme. “As a modeller I want to create a high poly model of the character so it can be implemented.” “As an animator I want to create a walking animation for the character, so the movement seems natural.” “As a texture artist I want to create a high detailed texture for the character to enhance the visual aesthetic of the game” 

## Sprint Board
**BACKLOG**
The backlog contains all the user stories identified by the team. This list will be updated as we continue development. Each week we will refine the backlog in order to determine what needs to be worked on in the future and present. 

**TO DO**
This column represents all the stories brought into the sprint during sprint planning. When a story is added to "To Do" assign the milestone for the current sprint from the Kanban board. When you want to work on a story assign yourself to the issue and move it to the “In Progress”. 

**IN PROGRESS**
This column represents all the stories being worked on. If a story requires review unassign yourself move the story to review and let the team know it needs to be reviewed. Once a story is done move it from here to “Done” 

**REVIEW**
This column is for stories that are being reviewed. The story stays in this column while it is being worked on for review. After review is done move it back to “In Progress” and assign the original team member to it and let them know what you found.
 
**DONE**
This column represents the stories completed during a sprint. At the end of every sprint this column will be archived.
 
## Sprint Process on GitHub
1.	After Demo
a.	Archive “Done Column”
b.	Remove “In Progress” stories from current milestone 
c.	Close current sprint “Sprint N” milestone 
2.	Backlog Refinement
a.	Change stories if necessary
b.	Add stories if necessary 
3.	Create a Milestone “Sprint N” N = current sprint + 1. Add description with goal
6.	Sprint Planning Meeting
a.	Pull in backlog items into the new sprint 
b.	Assign “In Progress” stories to the new sprint
c.	Assign the milestone to these new stories 
## Meetings
These are the types of meetings involved with scrum. We can change and edit these as necessary 

### Sprint Planning
This is done at the start of every sprint; we get together and look at the backlog and determine what stories to bring into our new sprint. _We can also do estimation here_. We also define a goal for the sprint. 

### Stand-up
This is a meeting that happens at the start of every day where we each take turns saying what we have done, what we are going to do that day and if something/someone is blocking us from something. We probably won't do this daily but should aim for at least twice a week

### Demo
Go through each of the stories completed during the sprint and show what was completed to the group. Find these in the milestone tab. If all issues are done, then close the milestone after. This is done at the end of every sprint 

### Backlog refinement 
We go through the tasks in the backlog and add notes and descriptions, we can also add new issues and order the backlog in priority. This is done at the end of a sprint. 

# Bug Reporting
To report a bug, create an issue with the Bug tag and write in the description:
1. The description of the bug including the branch version you are using; and if using a different version of unity note it here
2. How to reproduce the bug
3. The actual result 
4. The expected result 
5. Pictures or videos

### Example 
**Description**
While in the main cabin of the ship I was unable to walk. 
Branch: Master
Unity Version: 2019 

**Steps**
1. Walk into the cabin from the bridge

**Actual Result**
Once in the cabin the controls stopped working

**Expected Result**
Should be able to use the controls while in the cabin 

**Evidence**
_picture_

# Documentation
We can either use these wikis for documentation or a google doc and link it here

# Naming Conventions
1. Use camel case ex. thisIsAnExample.png. 
2. When working outside of the main unity file add your initials to the file name ex. characterModel_JJ.obj. 
3. All files in the main Unity project should specify if it's a global or level specific asset ex. playerMovementScript_global.js. overheadLight_levelOne.png. 

# File Structure 
The main Unity project folder is called "Station 6". Only finished work can be moved into the project.
The work in progress files go in the relevant folder under "Work in Progress"

# GitHub Process 
1. To start working on the Git Repo clone the project 
  a. git clone https://github.com/jonathangjackson/SeniorProject.git
2. If you aren't working in the master branch then create a new branch
  a. git pull
  b. git checkout -b _firstNameWIP_
    i. ex. git checkout -b jonathanWIP
3. To push changes 
  a. git add --all
  b. git commit -m "Message" 
  c. git push
4. Once done working 

# Communication
Discord link here? Or Slack?
