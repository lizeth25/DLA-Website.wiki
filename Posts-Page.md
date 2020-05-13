## Creating New Project Post

### Featured Image
In order for the thumbnail to be displayed in the projects page, an image must be selected as the featured image. This image will also be shown in the post itself as a header and it will automatically be the correct size.

### Excerpt Preview
In order for the Projects page to show a description of the project itself, there must be a short summary of this project in the excerpt settings when creating the post. This excerpt does not have to be the same as whatever content goes inside the post itself.

### Category
It is important to set the post as a Project category so that it appears in the Projects page. Additionally, to sort and filter the projects in the navigation bar, additional categories can be selected if appropriate to that post. 

### Other Customization Options
Disable comments with the comments toggle

## CSS 
In order for the featured image to appear as a header add these options to *Additional CSS* option in the theme customizer.

```css
/* CSS below for nav bar displayed in posts along with post page customization*/
/*Make content area where article is have a width of 68% and the browse projects bar have a width of 25%*/
.content-area.eleven.columns.project-post{
	width:68%;
}
.five.columns.post-nav{
	width:25%;
}
/*Customizes header for posts that are project*/
.project-post-title{
	background-color:white;
	display:inline-block;
	padding:10px;
}
/*Customizes posts that are project display by changing container size for only that post page*/
@media (max-width: 781px) and (min-width: 600px){
	.browse-projects.post-nav-container{
			width: 110%;
	}
	.content-area.eleven.columns.project-post{
		margin-left:30px;
	}
}
/* For nav bar displayed in phones, specifically for the posts page*/
@media (max-width: 599px){
	.browse-projects.post-nav-container{
			width: 100%;
	}
	.content-area.eleven.columns.project-post{
		margin-left:0px;
		margin-top: 10px;
		width:100%;
	}
	.five.columns.post-nav{
	width:100%;
	}
	.project-post-title{
		background-color:white;
		display:inline-block;
		padding:5px;
		font-size: 20px;
	}
}
```