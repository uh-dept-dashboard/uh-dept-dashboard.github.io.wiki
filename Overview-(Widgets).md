Widgets are UI components that provide a visualization of some aspect of research, teaching and service, either for individual faculty or for the department as a whole. 

When a page is retrieved in the dashboard, all of the widgets on that page read in their associated Widget Data files and use that data to display the visualization. 

The dashboard will have both "department" pages, which provide visualizations that aggregate data about research, teaching, and service across all faculty in the department, as well as "faculty" pages, which provide visualizations for a single faculty member's research, teaching, and service. Some visualizations make sense only at the department level (for example, throughput) while other visualizations make sense both for individual faculty as well as the entire department (i.e. research funding).  In general, when a visualization makes sense at both the individual and department levels, a single widget should be configurable for both contexts.

The Dashboard will also provide a way for a user to download Widget Data as one or more CSV files. That enables users to explore the data in different ways, perhaps using Excel or Tableau or Jupyter Notebooks.

## Widget Overview

### Department-level State

The following widgets provide a sense for the "state" of the Department that cannot be broken down to individual faculty member data. 

**Retention.**   In STEM disciplines, retention is a problem. Many students who start the degree program do not finish, and retention is a more significant issue for women and underrepresented groups. To help the department determine the extent to which retention is an issue, the Retention widget visualizes the number of unique students (not the number of seats) in the 100, 200, 300, and 400 level courses, plus the number of students who graduated. Ideally, after the 100 level, the number of students in the remaining levels will remain approximately constant, and all who make it to (say) the 300 level graduate.

The widget provides filtering to visualize retention for women and for underrepresented groups. 

Retention can be visualized as a snapshot for a single semester or AY, or as a trend over time. 

When national data is available on retention, then this can be integrated into the widget to provide a comparison of how well the department is doing relative to national statistics.

(Other ways to represent retention would be the percentage of students in the previous semester that are taking an ICS course this semester, or the percentage of students at a given level who eventually graduate.)

**Graduation Rate.**  It is important for departments to know changes in the number of graduates over time, as well as the proportion of graduates that are women and members of underrepresented groups.  The Graduation Rate widget visualizes this information.

The widget provides filtering to break down graduates by degree (B.A., B.S., M.S., PH.D).

Graduation Rate can be visualized as a snapshot for a single semester or AY, or (more usefully) as a trend over time. 

**Ranking.** A department's ranking is important for attracting undergraduates, graduate students, and faculty.  There are a variety of mechanisms for assessing reputation.  The much maligned US News and World Report rankings are nevertheless the go-to guide for parents and high school students, and so the Department's ranking there will have a significant impact on whether students decide to attend UH or go to a mainland school.

This widget will provide a visualization of the department's ranking from a variety of sources. Forbes has an article from September 2020: [Comparing The Major College Ranking Systems: How Methodology Matters](https://www.forbes.com/sites/michaeltnietzel/2020/09/20/comparing-the-college-ranking-systemshere-are-the-major-differences/#315d8f565c12), which is useful for the design of this widget.

Some disciplines may have their own ranking site. For example, in computer science, [csrankings.org](http://csrankings.org/) provides more fine-grained rankings: you can see rankings for different subdisciplines (AI, Databases, Theory, etc.)

In many cases, the absolute value of a ranking is difficult to assess without reference to the rankings of peer departments. Therefore, when the department dashboard is configured with a set of peer institution departments, this widget can show how this department's ranking compares to its peers.

Ranking can be shown as a snapshot for a given AY, as well as a trend over time.

This widget does not differentiate ranking for undergraduate vs graduate degree program. 

**Time to Degree.** All (undergraduate) degree programs at the University of Hawaii are designed to be completed in eight semesters. The Time To Degree widget provides data on how long students actually take to complete the degree. Ideally, most students who complete the degree program should complete it in eight semesters.

This metric is computed for a given semester by determining the entry semester for each student graduating in that semester. The entry semester is typically determined by finding the semester in which the student first took an introductory class in the degree program. 

Time to Degree can be visualized by a box and whiskers plot, which visualizes both the average and variability. 

Time to Degree can be rolled up into academic years, and then a sequence of box and whiskers plots can show how time to degree is changing over time. Increase in time to degree over time is a danger signal.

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