## Setup

The projects page is split into two columns (22% and 78% widths) using Wordpress *Columns* block:
1. **HTML Code Block** - creates navigation bar
2. **Recent Posts Block** - displays the recent posts categorized as projects in grid form

It also includes a Legacy Projects recent posts block in the bottom of the page. Projects with the category legacy automatically get added here and the latest posts block can also be customized using the example of Post Grid below. Currently it is set to display at most 6 posts.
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

### Navigation Bar (for Reference)
```html
<nav class="browse-projects">
    <h3 class="project-nav-header">Browse Projects</h3>
    <ul class="project-nav">
      <li class="nav-header"><a href="http://sites.middlebury.edu/dla/category/projects/featured-projects/"> FEATURED</a></li>
      <li class="nav-header"> DEPARTMENTS
                  <ul class="sub-categories">
                     <li><a href="http://sites.middlebury.edu/dla/category/projects/american-studies/" class="project-category-links">American Studies</a></li>
                     <li><a href="http://sites.middlebury.edu/dla/category/projects/arabic/" class="project-category-links">Arabic</a></li>
                    <li><a href="http://sites.middlebury.edu/dla/category/projects/dance/" class="project-category-links">Dance</a></li>
                    <li><a href="http://sites.middlebury.edu/dla/category/projects/film-media-culture/" class="project-category-links">Film and Media Culture</a></li>
                    <li><a href="http://sites.middlebury.edu/dla/category/projects/history/" class="project-category-links">History</a></li>
                    <li><a href="http://sites.middlebury.edu/dla/category/projects/history-of-art-and-architecture/" class="project-category-links">History of Art and Architecture</a></li>
                    <li><a href="http://sites.middlebury.edu/dla/category/projects/italian/" class="project-category-links">Italian</a></li>
                    <li><a href="http://sites.middlebury.edu/dla/category/projects/japanese/" class="project-category-links">Japanese</a></li>
                    <li><a href="http://sites.middlebury.edu/dla/category/projects/music/" class="project-category-links">Music</a></li>
                    <li><a href="http://sites.middlebury.edu/dla/category/projects/sociology-anthropology/" class="project-category-links">Sociology/ Anthropology</a></li>
                    <li><a href="http://sites.middlebury.edu/dla/category/projects/political-science/" class="project-category-links">Political Science</a></li>
                    <li><a href="http://sites.middlebury.edu/dla/category/projects/psychology/" class="project-category-links">Psychology</a></li>
                    <li><a href="http://sites.middlebury.edu/dla/category/projects/studio-art/" class="project-category-links">Studio Art</a></li>
                    <li><a href="http://sites.middlebury.edu/dla/category/projects/theater/" class="project-category-links">Theater</a></li>
                  </ul>
             </li>
             <li class="nav-header"> TOOLS/ PLATFORM
                  <ul class="sub-categories">
                    <li><a href="http://sites.middlebury.edu/dla/category/projects/animation/" class="project-category-links">Animation</a></li>
                     <li><a href="http://sites.middlebury.edu/dla/category/projects/audio-video-recording/" class="project-category-links">Audio and Video Recording</a></li>
                    <li><a href="http://sites.middlebury.edu/dla/category/projects/c/" class="project-category-links">C</a></li>
                    <li><a href="http://sites.middlebury.edu/dla/category/projects/digital-archives/" class="project-category-links">Digital Archives</a></li>
                    <li><a href="http://sites.middlebury.edu/dla/category/projects/digitization/" class="project-category-links">Digitization</a></li>
                    <li><a href="http://sites.middlebury.edu/dla/category/projects/filmmaking/" class="project-category-links">Filmmaking</a></li>
                    <li><a href="http://sites.middlebury.edu/dla/category/projects/middlebury-college-museum-of-art/" class="project-category-links">Middlebury College Museum of Art</a></li>
                    <li><a href="http://sites.middlebury.edu/dla/category/projects/open-access/" class="project-category-links">Open Access</a></li>
                    <li><a href="http://sites.middlebury.edu/dla/category/projects/open-sound-control-osc/" class="project-category-links">Open Sound Control (OSC) </a></li>
                    <li><a href="http://sites.middlebury.edu/dla/category/projects/r/" class="project-category-links">R</a></li>
                    <li><a href="http://sites.middlebury.edu/dla/category/projects/scalar/" class="project-category-links">Scalar</a></li>
                    <li><a href="http://sites.middlebury.edu/dla/category/projects/special-collections-archives/" class="project-category-links">Special Collections Archives</a></li>
                    <li><a href="http://sites.middlebury.edu/dla/category/projects/text-mining/" class="project-category-links">Text Mining</a></li>
                    <li><a href="http://sites.middlebury.edu/dla/category/projects/video-conferencing/" class="project-category-links">Video Conferencing</a></li>
                    <li><a href="http://sites.middlebury.edu/dla/category/projects/video-editing/" class="project-category-links">Video Editing</a></li>
                    <li><a href="http://sites.middlebury.edu/dla/category/projects/web-scraping/" class="project-category-links">Web Scraping</a></li>
                    <li><a href="http://sites.middlebury.edu/dla/category/projects/wordpress/" class="project-category-links">WordPress</a></li>
                    <li><a href="http://sites.middlebury.edu/dla/category/projects/xbox-kinect/" class="project-category-links">Xbox Kinect</a></li>
                 </ul>
             </li>
    </ul>
  </nav>
```