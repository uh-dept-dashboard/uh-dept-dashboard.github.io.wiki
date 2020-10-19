We want UH Department Dashboards to satisfy the following three top-level design goals:

*1. Departments can implement a dashboard with zero monetary cost and zero sysadmin overhead.* Dashboards should incur no hosting costs and no ongoing system adminstration overhead (i.e. database management, operating system upgrades, etc.) We propose to accomplish this by implementing the dashboard as a "static site" hosted by GitHub.  This implies: (1) the dashboard can be hosted without cost to UH; (2) there is no back-end application server or database to maintain; and (3) security issues are minimized.

*2. Departments can customize dashboard contents to support their individual needs.*  Different departments will have different needs regarding the collection, analysis, and display of teaching, research, and service data.  This project will provide a set of tools that departments can configure for their own needs. 

*3. Departments can extend the dashboard's capabilities.* The dashboard will be modular.  This is intended to make it as easy as possible for departments to implement new tool chains for collection, analysis, and display of data most suited to their needs.

How do we intend to achieve these design goals? Our current idea is to implement the dashboard as a GitHub repo that can be cloned by the "Dashboard Administrator" for a department. To stand up a new dashboard, the dashboard administrator will:

  1. Clone the base uh-dept-dashboard repo from GitHub. Let's say a dashboard is being created for the ICS Department. Then, the dashboard administrator might clone uh-dept-dashboard into a repo called ics-dept-dashboard.

  2. Edit a set of configuration files that specify the widgets in the dashboard, the faculty, and the keys to be used to access unlisted pages. 

  3. Run "download" scripts to download department-related data from various place (Banner, CES, DBLP and/or Google Scholar, MyGrants, UHF). This data is "temporary" and not stored in GitHub.

  4. Run "widget data" scripts that take the downloaded data and extract just the information required for the widget. Widget data is stored in GitHub.

  5. Commit the updated dashboard back to GitHub. It will now be available at a URL such as http://ics-dept-dashboard.github.io. This page will display any "public" widgets.  To access "unlisted" pages, the user needs to know a URL that is not easily guessable, such as http://ics-dept-dashboard.github.io/thUH6Err896mMm2eq5/.

In order to extend the dashboard, a department can:

  1. Write a new "download" script to download additional "temporary" data, if the data is not already available.

  2. Write a new "widget data" script to produce the data needed for the widget.

  3. Implement the widget. In many cases, the new widget could be a slight modification of an existing widget.

  4. Edit configuration files to put the new widget into the dashboard.

  5.  Commit the changes. 