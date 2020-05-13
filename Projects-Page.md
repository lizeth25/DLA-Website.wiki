## Setup

The projects page is split into two columns (22% and 78% widths) using Wordpress *Columns* block:
1. **HTML Code Block** - creates navigation bar
2. **Recent Posts Block** - displays the recent posts categorized as projects in grid form

### Navigation Bar
***Adding a Header***

To add a header title, copy the following code within the first <ul> tags where ```class="project-nav" ```
```html
<li class="nav-header"> {Header Name}
   <ul class="sub-categories">

   </ul>
</li>
```
Replace *{Header Name}* with desired name (i.e. Department). Then inside the <ul></ul> tags of the code, add the category links as shown below
 
***Adding Category Link***

Add the following line of code inside the corresponding header
```html
<li><a href="http://sites.middlebury.edu/dla/category/projects/{category-slug}/" class="project-category-links">{Category Name}</a></li>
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
.browse-projects{
	background-color: #34495e;
	padding: 1em;
	color: white;
}
.browse-projects ul{
		list-style:none;
}
.nav-header{
	font-size: 20px;
	margin: 0px 0px 0px -40px;
	color: white;
	padding-top: 10px;
	padding-bottom: 10px;
}
.nav-header a{
	color:white;
}
a.project-category-links{
	color:white;
}
ul.wp-block-latest-posts.wp-block-latest-posts__list.aligncenter.is-grid.columns-3.has-dates{
	margin: 0px 0px 0px 0px;
}
.wp-block-columns.project-page{
	width:150%;
}

/* For nav bar displayed in tablets*/
@media (max-width: 781px) and (min-width: 600px){
	.browse-projects{
		width:60%;
	}
	.wp-block-column:nth-child(2n).projects-grid-container  {
			margin-left: -95px;
			flex-basis: calc(65%)!important;
    flex-grow: 0;
	}
	.wp-block-columns.project-page{
		width:100%;
	}
}
/* For nav bar displayed in phones*/
@media (max-width: 599px){
	.browse-projects{
		width:85%;
	}
	.wp-block-columns.project-page{
		width:100%;
	}
}
```