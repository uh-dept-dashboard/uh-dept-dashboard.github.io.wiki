Widgets are UI components that provide a visualization of some aspect of research, teaching and service, either for individual faculty or for the department as a whole. 

When a page is retrieved in the dashboard, all of the widgets on that page read in their associated Widget Data files and use that data to display the visualization. 

The dashboard will have both "department" pages, which provide visualizations that aggregate data about research, teaching, and service across all faculty in the department, as well as "faculty" pages, which provide visualizations for a single faculty member's research, teaching, and service. Some visualizations make sense only at the department level (for example, throughput) while other visualizations make sense both for individual faculty as well as the entire department (i.e. research funding).  In general, when a visualization makes sense at both the individual and department levels, a single widget should be configurable for both contexts.

The Dashboard will also provide a way for a user to download Widget Data as one or more CSV files. That enables users to explore the data in different ways, perhaps using Excel or Tableau or Jupyter Notebooks.

## Widget Overview

### Department-level State

The following widgets provide a sense for the "state" of the Department that cannot be broken down to individual faculty member data. 

  * [Retention](https://github.com/uh-dept-dashboard/uh-dept-dashboard.github.io/wiki/Widget:-Retention)
  * [Graduation Rate](https://github.com/uh-dept-dashboard/uh-dept-dashboard.github.io/wiki/Widget:-Graduation-Rate)
  * [Ranking](https://github.com/uh-dept-dashboard/uh-dept-dashboard.github.io/wiki/Widget:-Ranking)
  * [Time to Degree](https://github.com/uh-dept-dashboard/uh-dept-dashboard.github.io/wiki/Widget:-Time-To-Degree)

**Graduate Student Support.** The health of a graduate degree program, and its ability to attract new students, depends upon the ability to offer financial support in the form of teaching assistantships and graduate assistantships. Ideally, 100% of students in a graduate program are provided support.

The Graduate Student Support widget provides the number of graduate students receiving TAs and RAs for a given semester, as well as the number of graduate students not receiving any support. 

This widget can provide trends in graduate student support over time. Ideally, the trend is constant or increasing. 

If peer departments are specified, then those departments can be queried and the results integrated into the widget so that these numbers can be compared to peers.


Teaching

  * CourseEvalResponse (for each "common question" appearing on all course evals for the department's courses)

Research

  * Grants
  * Publications

Student Mentorship
  * Mentorship

Service

  * Service