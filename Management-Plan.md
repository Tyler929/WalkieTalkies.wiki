# Github Management Plan
### Repository Plan

Through extensive planning, our team has decided to restart our CSP projects and have cloned Mr. Mortensen's repository for our own. With this, we've added Mr. Mort's .gitignore recommendations. Also, we have removed any type of .idea file from the git tree by simply deleting the folder. It is also possible to remove it using command:
`git rm --cached -r .idea`

### Commit Merging Guide

To get past troubles with overlapping commits, we added a feature in slack to confirm each commit during a certain time which has proved to work efficiently. Although we have already considered and tried the use of pull requests and branching techniques, we have ultimately decided to use our slack feature as it proves easier to communicate with other members. 

If our team runs into trouble with overlapping merges, we will revert to pull requests and introduce different branching techniques in order to avoid conflicts within code segments. In our slack, we have a complete history of commits which includes a request for each member during every commit.

Step 1: Add plan to commit / whats being committed under our thread in our channel. 

Step 2: Wait for approval from technical officer (Katie).

Step 3: Be happy because your commit was successful. 


### Pull Requests

When working on a file with another, create a new branch and both create a pull request once committed. Then, merge the new branch created with both codes committed into the main branch named _main_.

**Branching procedure:**

Step 1: Navigate to the bottom right of your screen of IntelliJ and create the branch.

Step 2: Update the branch with the code and create pull request.

Step 3: TO Or Git Admin will approve and pull code. 

Step 4: Merge the branch into main and you are all set.

**Requirements:**

- Only make branch if a pull request is needed or you must when working on the same file(s). 
- DO NOT name the branch **main** or **walkietalkiebranch**.
- Wait for TO's (Katie) or Github Admins (Tyler) approval.

<br>

# Raspberry Pi Generation 3 Deployment Guide

Step 1: Connect Raspberry Pi to keyboard, mouse, and monitor. Run the raspberry pi and make sure that there is enough space to set up a virtual environment and to carry out deployment. 

Step 2: Set up a virtual environment using the commands prompted by Raspberry pi. 
<br>
<br>

**Update Process**

All on Raspberry pi

Step 1: cd ~/WalkieTalkies

Step 2: virtualenv -p /usr/bin/python3 WalkieTalkies

Step 3: source WalkieTalkies/bin/activate

Step 4: git pull

Step 5: source WalkieTalkies/bin/activate

Step 6: pip install -r requirements.txt

Step 7: sudo systemctl restart WalkieTalkies.service

Step 8: Shut down raspberry pi

Step 9: Turn off raspberry pi and unplug it

Step 10: Plug raspberry pi back in and urn it on

Step 11: Type website url into browser and update should be performed

**Nginx Configuration File**

server {
    listen 80;
    listen [::]:80;
    server_name walkietalkies.cf;

    location / {
        include proxy_params;
        proxy_pass http://unix:/home/pi/WalkieTalkies/WalkieTalkies.sock;
    }
}

**Service Configuration File**

[Unit]

Description=Gunicorn instance to serve WalkieTalkies web project

After=network.target


[Service]

User=pi

Group=www-data

WorkingDirectory=/home/pi/WalkieTalkies

Environment="PATH=/home/pi/WalkieTalkies/WalkieTalkies/bin"

ExecStart=/home/pi/WalkieTalkies/WalkieTalkies/bin/gunicorn --workers 3 --bind unix:WalkieTalkies.sock -m 007 main:app


[Install]

WantedBy=multi-user.target


# Scrum Board Policies
**Here we discuss our policies and how we organize our Github spaces to be successful.**

### READme
Our READme is used for time boxed entries every week and keeping team members accountable for their weekly assignments. We also included a short website description, a picture of our homepage, and a table of contents for easy navigation. Everything we implement into our READme has the purpose of making it easy for users to access and explore. During Friday Deliveries, I like how we can use the READme as a guide and prepare every topic we want to deliver beforehand. [Click here to learn more about READme!](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes) 

### Issues
Issues are created when a new task needs to be completed. One scrum team member is assigned to an issue to indicate that it's their job to complete it. Sometimes, I find it hard to decide what issue to assign to who. Also, for great Scrum Team management, I believe the Scrum Master should assign everybody a specific task and manage the completeness of these tasks throughout the week. Multiple scrum team members can be assigned to one issue to collaborate on it. Milestones are also added to indicate the week of the assignment. Lastly, we add labels that clearly show who the issue is assigned to and to add a little color to our Scrum Board. To improve the management of issues in trimester two, I think it's vital to confirm that each issue has an assignee, checkboxes, tangibles, and a milestone. These issues should also be placed in the correct columns within the Scrum Board and be updated as the issue progresses. [Click here to learn more about issues!](https://docs.github.com/en/issues/tracking-your-work-with-issues/about-issues)

### Project Board
Our Project Board is where issues are displayed. Four columns called 'To Do', 'In Progress', 'In Review', and 'Complete' are used to indicate the progress made on a particular issue. While working on the scrum board, I like the four columns for organizing our issues and having milestones to know what week a particular issue was made. The issues start in the 'To Do' column. When at least one task is completed and checked off in an issue, it gets moved to 'In Progress'. When all tasks are completed, the issue is moved to 'In Review'. Challenges occur when a group member doesn't complete their work, so our delivery product looks incomplete. At this point, each team member will look over the issue and confirm that it is finished, and the issue will be moved to the 'Completed' column. During trimester one in the Python Experts group, I noticed this when Tyler Hickman was the Scrum Master and organized his Scrum Board effectively despite having trouble with group members completing their work. [Click to learn more about project boards!](https://docs.github.com/en/issues/organizing-your-work-with-project-boards/managing-project-boards/about-project-boards) 
<br>

# Design Plan
Purple theme with circular image elements 
### Requirements 
- Make sure that all pages flow fluidly and are the same between one another 

- Making a switch between the background purple to a dynamic back ground
 
- Make css files to transfer over for every page rather than designing every page

- Use bootstrap to execute main design elements

- Make sure extends and jinja is executed correctly

- Design [Design Padlet ](https://padlet.com/kamya04mahendru/u2t64vrl8q6bjdic)
### Ideas 
- Font: Still deciding on 

- Color: Purple/ Lavender 

- Wireframe: [In progress](https://www.canva.com/design/DAEomzY4HxE/cmAvGTtzra4ZWqweLoajSA/view?utm_content=DAEomzY4HxE&utm_campaign=designshare&utm_medium=link&utm_source=sharebutton)

# Current Create Task Plans
### Katie
- Make an rgb feature but with student art or an art facts api
- Leaning more towards rgb feature
### Kamya
- Homework helper webpage with tutoring services 
### Kaavya
- Restaurant review webpage
### Tyler
- Make a small scavenger hunt for users to interact with
- Has an art theme

# Release Day Policies
### Expectations
- If there is a Friday delivery: 
  - All members are done with their work by Thursday at 6 pm so the scrum master can add tangibles and there won't be any late work/miscommunication.
- If there is a Monday delivery:
  - All members are done with their work by Sunday at 6 pm so the scrum master can add tangibles and there won't be any late work/miscommunication.
- If any work is done past 6 pm, those individuals will have to add their own tangibles and move the issue into the correct column to be ready for release day.
- All task check boxes are completed.
- If group members are unable to complete their work, they will communicate in the slack channel about their issue.

### Deployment
- Deployment is on track to happen on 12/9/21 on a Raspberry Pi Generation 3. Our Deployment Manager Kaavya will update the website after a major feature is completed. For example, if all team members finish a minilab or an about me page, Kaavya will update the website. If a team member needs the website updated urgently, they should go directly to Kaavya to see if she can make that possible.
