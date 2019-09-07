Welcome to the portfolio-sweep wiki!

# Goal
Provide a dashboard of reports on how projects are progressing and teams are performing based on data in Jira encompassing all projects and teams.

# Application
"Portfolio Sweep" analyses a number of projects in Jira and generates reports about them. The reports display charts and aggregate data on how projects are progressing and teams are performing.

## Underlying thought

Getting a quick overview of how numerous projects are progressing and teams are performing should be:
* Automatically produced (no manual creation of reports)
* Uniform for all projects
* Accessible without requiring domain knowledge (of the project) of the reader
* Always up to date with the data in Jira
* Linked to more detailed data in Jira

Rather than have individuals create multiple dashboards for multiple projects, the reporting should be done automatically based on the structure of the data. 

## Charts

### Release Burn-up chart
### Project structure map (project -> epics -> issues)
### Time estimated / time spent chart
### Time spent on closed issues (to identify outliers)
### Opened / Closed defects
### Velocity over time

# History

I have created the original version of this application for a product company developing and maintaining a number of closely related products where different teams were working in different ways, e.g:
* Scrum / Kaban (sprints, no sprints)
* Story points / estimates in time / no estimates
* Using subtasks in various ways

A clear overview of progress of the portfolio was missing and data in Jira was:
* Data per team was difficult to find (at some point links were put in a Wiki page, which was getting outdated quickly)
* Jira reports were not always working correctly (especially when subtasks were used)
* Opening Jira reports required domain knowledge (e.g. "for what version do you want the version report?")

The original version was written in Java.
