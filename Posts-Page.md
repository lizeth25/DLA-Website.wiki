## Creating New Project Post

### Featured Image
In order for the thumbnail to be displayed in the projects page, an image must be selected as the featured image. This image will also be shown in the post itself as a header and it will automatically be the correct size.

### Excerpt Preview
In order for the Projects page to show a description of the project itself, there must be a short summary of this project in the excerpt settings when creating the post. This excerpt does not have to be the same as whatever content goes inside the post itself.

### Category
It is important to set the post as a Project category so that it appears in the Projects page. Additionally, to sort and filter the projects in the navigation bar, additional categories can be selected if appropriate to that post. 

## CSS 
In order for the featured image to appear as a header add these options to *Additional CSS* option in the theme customizer.

```css
ul.wp-block-latest-posts.wp-block-latest-posts__list.aligncenter.is-grid.columns-3.has-dates{
	width: 90%;
	margin: 0px 0px 0px 0px;
}

h1.entry-title{
	background-color:white;
	display:inline-block;
	padding:10px;
}
.content-area.eleven.columns{
	width:100%;
}
```