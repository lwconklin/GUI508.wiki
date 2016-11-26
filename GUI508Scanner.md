# This is a C# .NET windows desktop application.

## GUI508Scanner
Program has two basic functions.

1. Parsing.

  a. Where is source code? Finding all aspx pages.  
  b. Parsing all aspx pages for a predetermined set of ASP.Net server-side controls.  
  c. Validation of the found ASP.Net server-side controls.  
  d. Determined in any accessibility issues exist at the page level instead of at the control level.  
  e. A very minor html validation of html headers. I.e. &lt;h1&gt; becomes before &lt;h2&gt;.  


2. Display.  
a. Grid display showing all ASP.Net server-side controls found.  
  
[[https://github.com/lwconklin/GUI508/blob/master/GUI508/Documentation/image001.png|alt=Grid display showing all ASP.Net server-side controls found]]
Above picture shows us first page of an application. Rows in light yellow may have a 508 issue.

We see the type of control. In this case we see a mixture of link buttons, images, and image buttons. Because a row is not highlighted does not mean there is not an issue. It could be the control has alternate text for a screen reader but the text is not meaningful. The actual line number of the control, the aspx page name, and where that file is located are all shown. This does a couple of things.

1. Gives the development manager and developer a quick overall.
2. Allows for quick drill downs.
3. A drill down display for an individual display ASP.Net server-side controls.

[[https://github.com/lwconklin/GUI508/blob/master/GUI508/Documentation/image003.png|alt=Individual display of ASP.Net server-side control]]  

Actual declarative control syntax is available.

[[https://github.com/lwconklin/GUI508/blob/master/GUI508/Documentation/image005.png|alt=Actual declarative control syntax is available]]

Meaningful text included showing why ASP.Net control was flag as not being 508 complaint.

[[https://github.com/lwconklin/GUI508/blob/master/GUI508/Documentation/image007.png|alt=Meaningful text showing why ASP.Net control is not 508 complaint]]

The text of the messages are stored in an xml file. The descriptive text can be changed outside of the program using nothing more than notepad.

## ASPX Controls
Gui508 is design so it easily be to add new aspx controls. The initial release, the following controls have been added.

* Radio button control. The RadioButton server control permits you to intersperse the radio buttons in a group with   other content in the page.
* Link button control.  LinkButton control is to create a hyperlink-style button on the Web page.
* Image button control. The ImageButton control is to display an image that responds to mouse clicks.
* Literal control. Reserves a location on the Web page to display static text and or HTML.
* Image map. Creates a control that displays an image on a page. When a hot spot region defined within the ImageMap control is clicked, the control either generates a postback to the server or navigates to a specified URL.

### Example of the Process/pipeline of source code to actual html page.
GUI508Scanner reports that controls on content.aspx page have accessibility issues. Each control is highlighted in light yellow. We can see the ASP.NET ImageButton and is located at line number 93. We now know the source code file and the type of aspx control. Next we can drill down to the actual code. We can see the image button’s actual code. In this case the rule not being followed is that the alternate text has not been included.  However we can see the tool tip text is being used. Now the decision is will tool tip be ok or alternate text still should be used.

>&lt;  
  asp:ImageButton  
  ID="btnClear_Survey"  
  runat="server"  
  Text="Clear"  
  Tooltip="Remove the associated Survey from this course"  
  OnClick="bttnClearSurvey_Click"  
  ImageUrl="~/Assets/Images/Icons/delete.gif"  
  OnClientClick="return confirm('Are you sure you want to REMOVE the survey?')"  
 /&gt;


The next three items show 1. ASP .Net Control, 2. HTML code generated from ASP .Net control, and 3. rendered HTML page in the browser.

### 1. Partial view of an ASPX page.
> &lt;  
>  asp:ImageButton  
>  ID="btnSmFont"  
>  runat="Server"  
>  CausesValidation="false"  
>  BorderWidth="1px"  
>  ImageUrl="Assets/Images/Icons/sm_font.gif"  
>  ImageAlign="absmiddle"  
>  CssClass="imgFonts"  
>  OnClick="btnSmFont_Click"  
&gt;

### 2. Generated HTML Code.
> &lt;  
  input type="image"  
  name="ctl00$btnSmFont"  
  id="ctl00_btnSmFont"  
  class="imgFonts"  
  src="Assets/Images/Icons/sm_font.gif"  
  align="absmiddle"  
  style="border-width:1px;  
  border-style:solid;  
  border: solid 1px #ACA899"  
/&gt;

### 3. Partial view of rendered HTML page.

[[https://github.com/lwconklin/GUI508/blob/master/GUI508/Documentation/image008.png|alt=Partial view of rendered HTML page]]







