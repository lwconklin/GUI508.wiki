Welcome to the GUI508Scanner wiki!

This is a C# .NET application windows desktop application.

## GUI508Scanner
Program has two basic functions.

1. Parsing.

* Where is source code? Finding all aspx pages.
* Parsing all aspx pages for a predetermined set of ASP.Net server-side controls.
* Validation of the found ASP.Net server-side controls.
* Determined in any accessibility issues exist at the page level instead of at the control level.
* A very minor html validation of html headers. I.e. &lt;h1&gt; becomes before &lt;h2&gt;.

2. Display.

* Grid display showing all ASP.Net server-side controls found.

[[https://github.com/lwconklin/GUI/blob/master/img/octocat.png|alt=octocat]]

Above picture shows us first page of an application. Rows in light yellow may have a 508 issue.

We see the type of control. In this case we see a mixture of link buttons, images, and image buttons. Because a row is not highlighted does not mean there is not an issue. It could be the control has alternate text for a screen reader but the text is not meaningful. The actual line number of the control, the aspx page name, and where that file is located are all shown. This does a couple of things.

    1. Gives the development manager and developer a quick overall.
    2. Allows for quick drill downs.
    3. A drill down display for an individual display ASP.Net server-side controls.

[[https://github.com/lwconklin/GUI/blob/master/img/octocat.png|alt=octocat]]
Actual declarative control syntax is available.

[[https://github.com/lwconklin/GUI/blob/master/img/octocat.png|alt=octocat]]

Meaningful text included showing why control was flag as not being 508 complaint.

[[https://github.com/lwconklin/GUI/blob/master/img/octocat.png|alt=octocat]]

The text of the messages are stored in an xml file. The descriptive text can be changed outside of the program using nothing more than notepad.

## ASPX Controls
Gui508 is design so it easily be to add new aspx controls. The initial release, the following controls have been added.

* Radio button control. The RadioButton server control permits you to intersperse the radio buttons in a group with   other content in the page.
* Link button control.  LinkButton control is to create a hyperlink-style button on the Web page.
* Image button control. The ImageButton control is to display an image that responds to mouse clicks.
* Literal control. Reserves a location on the Web page to display static text and or HTML.
* Image map. Creates a control that displays an image on a page. When a hot spot region defined within the ImageMap control is clicked, the control either generates a postback to the server or navigates to a specified URL.




