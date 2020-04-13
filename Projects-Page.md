## Setup

The projects page is split into two columns (22% and 78% widths) using Wordpress *Columns* block:
1. **HTML Code Block** - creates navigation bar
2. **Recent Posts Block** - displays the recent posts categorized as projects in grid form

### Navigation Bar
***Adding a Header***

To add a header title, copy the following code inside the first <ul> tags
```html
<li class="nav-header"> {Header Name}
   <ul>

   </ul>
</li>
```
Replace *{Header Name}* with desired name (i.e. Department). Then inside the <ul></ul> tags of the code, add the category links as shown below
 
***Adding Category Link***

Add the following line of code inside the corresponding header
```html
<li><a href="http://llucero.middcreate.net/blog/category/projects/{category-slug}/" class="project-category-links">{Category Name}</a></li>
```
where *{category-slug}* is replaced with the appropriate slug for your category (i.e. english) and *{Category Name}* is replaced with the appropriate category name (i.e. English)

### Posts Grid
The grid was created using the Wordpress *Recent Posts* block. The following settings were set: 

1. Post Content Settings 
   1. Show excerpt enabled
   2. Max number of words displayed : 15
2. Post meta settings 
   1. Display post date enabled
3. Featured Image Settings 
   1. Display featured image enabled
   2. Image size : Medium
   3. Image Alignment : Center
4. Sorting and Filtering
   1. Order by : A &rarr; Z
   2. Category : Projects
   3. Number of items: 100 
   4. Number of columns : 3


## CSS
The following code can be added to the *Additional CSS* option in the theme customizer to modify the navigation bar view 
```css
nav.browse-projects{
	background-color: #34495e;
	padding: 1em;
	color: white;
}
nav ul{
	list-style:none;
}
li.nav-header{
	font-size: 20px;
	margin: 0px 0px 0px -40px;
	color: white;
	padding-top: 10px;
	padding-bottom: 10px;
}
.pt-cv-colsys{
	margin: 0px 0px 0px 50px;
}
a.project-category-links{
	color:white;
}
```