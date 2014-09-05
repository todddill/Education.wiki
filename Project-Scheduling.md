There are many, many ways to do this.  There countless books, webinars, podcasts, blog posts, whatever, that give advice on the "best" way to do this.  The key is to find a methodology that works for your team.  Every team is different, and what works for one may not work for another.  Study up on it, find some techniques, try them, analyze effectiveness and efficiency, rinse, repeat.  We call this agile with a little "a".  Don't get caught up in the ceremony, so what if what you are doing isn't pure Scrum.  If it works for your team, go for it.  And don't be afraid to make changes if what you are doing isn't working.  What I have outlined below has worked for my teams, and as I have advised, I have borrowed from a few agile methodologies, trying and failing, and trying again.

## Business Requirements

Initially you'll want to break requirements into high level phases or "epics".  These will likely become your major releases.  For example, the business wants the web site to do **online registration** and serve as a **customer portal**.  These would likely be two features.  You'll then break the "epics" into "features".  For online registration, you might have features like **add new user**, **register**, **delete registration**, etc.  You'll then want to break "features" into "stories", which for **add new user** might be **add user dialog**, **search for existing user**, **authorize user**.

These epics, features and stories will be what the team estimates so that the project can be accurately planned.  These will make up the _project backlog_.

## Estimating Time
### Scrum Ceremony - Backlog Grooming
In the Scrum methodology, we have a regular meeting - usually weekly - where we go over the project backlog, which are all the epics, features and stories that make up the project.  You wont get through the whole backlog, so you want to focus on work that will be done in the upcoming implementation cycle, called a _sprint_.  Focus here first, then move on to other work if time permits.  This meeting is typically right around an hour and it is important to not get into detailed design in this meeting or you'll never get through the backlog.  

Rather than estimate time - estimate complexity.  One technique for doing this is [planning poker](http://en.wikipedia.org/wiki/Planning_poker).  The team should set a relative scale for this.  For me, it typically goes something like this:
* 1 is something where I know exactly what I need to do and where I need to do it.  No questions and a minimal amount of work.  The smallest amount of complexity.
* 2 is something where I know exactly what I need to do and where I need to do it.  No questions and a larger amount of work compared to a one.  A small amount of complexity.
* 3 is something where I know pretty much what I need to do and where I need to do it.  I might have a few questions but I know where to go to get the answers.  A small to medium amount of complexity.
* 5 is something where I have some questions and will need to do some research. A small to medium amount of work will be needed.
* 8 is something where I have questions and will need to a significant amount of research. Really don't know how much work is needed at this point.
* 13 and higher are things where very little is known about the requirement and complexity seems significant.  These stories will likely be broken into smaller stories as more is learned.

Another technique that can be used at a high level (epic or feature) is T-Shirt sizing.  This is where you'll size backlog items as **small**, **medium**, **large**, **extra large**, etc. relative to one another.  If one task seems **small**, than another that feels bigger may be sized at **medium**.  This is useful to give management when they are trying gauge projects for the coming quarter perhaps.  They don't want to take on too many **extra larges** or too few **smalls**.

As you learn more, gain more experience in the project space, many of the more complex, higher level epics, features and stories will be broken down into more specific, lower complexity tasks.  The team will establish a velocity for how many task points can be completed in a sprint.  Initially, the velocity will be low and will involve fewer, more complicated tasks.  But as time goes on - usually after 3 sprints - the team will get better at estimating, they'll learn more about each other and the project domain.  This will result in a higher, more stable velocity, with the team taking on more points.  Task sizes will stabilize also with few high complexity tasks.

The estimation techniques discussed so far are based on consensus from the team that whatever is being estimated feels like it is one thing or another based on some knowledge of the task.  Other estimation techniques are a little less relative in nature.  Some may involve identifying countable components of the systems, then applying some time or complexity based metric to these in order to provide an educated estimate with increased accuracy.  Some examples of countable components are things like:

* Input data flows
* Output data flows
* Business events
* Human systems / manual processes
* Automated systems / processes
* Stakeholders
* Uncertain connections
	
Whatever the technique, estimations are not set in stone.  They are estimates.  Change is inevitable and the longer the team is engaged with the project, the more they will learn, and re-estimation will be necessary in order to verify the accuracy of a projected target release date.  Some initial estimates will go up as complexities are realized, some will go down as the team learns many tasks are not as difficult as they originally projected.  If re-estimation causes the targeted release date to extend, the business has the option to:
* **add time** - change the release date
* **add resources** - add more people to the project.  This is a sliding scale, not a direct 1 to 1 correlation between velocity and resources.  Twice as many resources will not necessarily double the velocity.  Must consider on-boarding and management of new resources, as well as division of tasks so that additional resources will compliment rather than impede one another.
* **reduce scope** - a reduction in scope should not equate to a reduction in quality.  Do not eliminate or reduce testing for example.  Consider moving optional features to a future release.

Estimates can be qualified with assumptions.  If they are, record those with the story so that if the assumptions prove false, there will be understanding about why the story needed to be re-estimated and assist the team in giving a more accurate estimate on the story.  Be sure to also record any dependencies that will impact the team's ability to deliver on the the story.  Stories with external dependencies should also be prioritized high so that the team can learn about any negative impact from the dependency early in the sprint.

## Prioritization
### Scrum Ceremony - Backlog Grooming
Once we have some tasks estimated or sized, we can begin rank them in the order to be worked.  Some guidelines for this are:
* Give higher complexity or higher risk tasks higher priority - you want to fail fast.  Taking on a high complexity task late in the project is very risky because if something doesn't go as planned, it will definitely impact the delivery date and leave the business little time to adjust to the schedule change.
* Provide features with the highest business value early.  The key is to give the business an opportunity to release early with minimally marketable features. This will also give the project team early feedback.

There will always be more to do than fits into the time available to do the work.  The dynamics of the world mean that there will be changes that necessitate negotiation and re-planning.  Any changes in scope or schedule must be communicated to the client as early as possible

## Allocating resources
### Scrum Ceremony - Sprint Planning
Another re* gular meeting in the Scrum methodology is the sprint planning meeting where the team decides what work it will commit to in the upcoming implementation cycle or sprint.  This meeting occurs just before the sprint.  Basically, the team will work through a prioritized and sized backlog - a well groomed backlog - and chooses which stories it will take on for that period.  Be aware of dependencies in the stories.  Certain stories may need to be complete before the start of other stories no matter what the current priority is on the backlog.

## Tracking the schedule
These are some tools that can be used to track the project schedule and do project planning.  One of the keys to successful project planning is visibility and transparency.  Any member of the project team or management should be able to understand exactly where the project is in the development cycle at anytime.  This can be done through the use of information radiators like the ones linked below.
* [Burndown Chart](http://en.wikipedia.org/wiki/Burn_down_chart)
* [Kaban Board](http://en.wikipedia.org/wiki/Kanban_board)
* [Gantt Charts](http://en.wikipedia.org/wiki/Gantt_chart)

## Resources
* [Have We Finished Yet?](http://www.systemsguild.com/havewefinsihed.htm)


