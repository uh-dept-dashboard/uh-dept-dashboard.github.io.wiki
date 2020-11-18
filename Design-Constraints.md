## Design Goals

We want UH Department Dashboards to satisfy the following top-level design goals:

*1. Academic units can implement a dashboard with no monetary cost and no system administration overhead.* Dashboards should incur no hosting costs and no ongoing system administration overhead (i.e. database management, operating system upgrades, etc.) We propose to accomplish this by implementing the dashboard as a "static site" hosted by GitHub.  This implies: (1) the dashboard can be hosted without cost to UH; (2) there is no back-end application server or database to maintain; and (3) OS-level security issues are minimized. 

Implementing the dashboard as a static site at GitHub imposes constraints on what the dashboard can show and what it can do.  Most importantly, any data available on the dashboard must be effectively "public".  Therefore, the dashboard cannot manipulate any data containing personally identifiable information (PII) about students. It cannot provide private information about faculty. Finally, as a consequence of the static site implementation, updating the dashboard cannot be done by logging in to it and filling out forms; instead, updates happen by running scripts and republishing the site.

*2. Academic units can tailor their dashboard to support their individual needs.*  Different departments will have different needs regarding the collection, analysis, and display of teaching, research, and service data.  This project will not result in a monolithic, "one size fits all" dashboard. Instead, the project will provide a library of "widgets" that academic units can select from and configure to address their individual  needs. 

*3. Academic units can extend their dashboard's capabilities.* The dashboard will have a modular, "tool chain" design.  This is intended to make it as easy as possible for academic units to implement ways to collect, analyze, and display the data most suited to their goals. Tool chains developed for one unit can be shared with other units without requiring them to share their data.

*4. Data is not "locked in" to the dashboard.*. The dashboard will allow faculty to download the data in .csv format. This makes it easy for faculty to explore the dataset and hopefully discover new measures and/or analyses that can be helpful to improving the academic unit.

## Instantiating a new dashboard

The dashboard is implemented as a GitHub repo that can be cloned by the "Dashboard Administrator" for an academic unit. To stand up a new dashboard, the Dashboard Administrator can:

  1. Clone the base uh-dept-dashboard repo from GitHub. Let's say a dashboard is being created for the ICS Department. Then, the dashboard administrator might clone uh-dept-dashboard into a repo called ics-dept-dashboard.

  2. Edit a set of configuration files that specify the widgets in the dashboard, the faculty, and the keys to be used to access unlisted pages. 

  3. Run "download" scripts to download department-related data from various place (Banner, CES, DBLP and/or Google Scholar, MyGrants, UHF). The data obtained from these download scripts is "Temporary data": it is not stored in GitHub, and it may potentially contain PII about students. (Thus, the Department Administrator must be certified to manipulate this data and must adhere to UH regulations regarding its management).

  4. Run "widget data" scripts that take the downloaded data and extract the information required for one or more widgets. This "Widget data" contains no PII, is FERPA compliant, and can be stored in an external service like GitHub.

  5. Configure "public" and "unlisted" pages. Each dashboard has a public landing page with widgets that the academic unit chooses to make available to anyone with the top-level URL to the dashboard.  In addition to the public landing page, the dashboard contains a set of "unlisted" pages. The pages are not password-protected, but they are "hidden" by including a long difficult-to-guess string of characters in the URL.  This is the same way Google, YouTube, and other sites provide "unlisted" pages. Note that you cannot guarantee that "unlisted" pages will not be publicly revealed if the URL gets circulated, much the same way that you cannot guarantee that a password-protected page will not be revealed if the username and password is not circulated. This is one reason why the dashboard cannot contain any PII about students. Unlisted pages can be useful to restrict access to pages that show, for example, aggregate metrics about course evaluation data and their trends over time in the department. This is data that is useful to faculty members within the department.

  5. Commit the dashboard to GitHub. It will now be available at a URL such as http://ics-dept-dashboard.github.io. This page displays the "public" widgets.  To access the "unlisted" pages, the user will need to know a URL that is not easily guessable, such as http://ics-dept-dashboard.github.io/thUH6Err896mMm2eq5/.

## Extending a dashboard with new functionality

In order to extend the dashboard, the Dashboard Administrator can:

  1. Write a new "download" script to download additional "temporary" data, if the data is not already available.

  2. Write a new "widget data" script to produce the data needed for the widget.

  3. Implement the widget display component. In many cases, the new widget could be a slight modification of an existing widget.

  4. Edit configuration files to put the new widget into the dashboard.

  5.  Commit the changes. 