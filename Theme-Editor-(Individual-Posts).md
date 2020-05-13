### Note 
Please make a backup of the site !!! 

This is the theme editor, so whenever making any changes made here, make sure your syntax is correct

Also, check to see if starting code below matches your starting code
The two files we are working with are ```content-single.php``` and ```single.php```

### Content-Single Before
```
<?php
/**
 * @package flaton
 */
global $flaton;
?>

<article id="post-<?php the_ID(); ?>" <?php post_class(); ?>>
	<header class="entry-header">
		<?php the_title( '<h1 class="entry-title">', '</h1>' ); ?>

		<div class="entry-meta">
			<?php flaton_posted_on(); ?>
		</div><!-- .entry-meta -->
	</header><!-- .entry-header -->

	<div class="entry-content">
		<?php if( isset( $flaton['single-featured-image'] ) && $flaton['single-featured-image'] ) : ?>
			<?php if( has_post_thumbnail() ) : ?>
				<div class="post-thumb">
					<?php the_post_thumbnail(); ?>
				</div>
			<?php endif; ?>
		<?php endif; ?>
		<?php the_content(); ?>
		<?php
			wp_link_pages( array(
				'before' => '<div class="page-links">' . __( 'Pages:', 'flaton' ),
				'after'  => '</div>',
			) );
		?>
	</div><!-- .entry-content -->

	<footer class="entry-footer">
		<?php flaton_entry_footer(); ?>
	</footer><!-- .entry-footer -->
</article><!-- #post-## -->

```

### Content-Single After
To make our post page customized, we added an if statement to check that we are currently dealing with a post that is a project. This assures us that all posts are not also customized this way. 

Specifically, we deleted: ``` <?php the_title( '<h1 class="entry-title">', '</h1>' ); ?> ``` so that the custom title format isnt displayed and rather we display it with a customized featured image along with our personalized class title called ```entry-title project-post-title```. Also moved the date and publishing info (meta) was moved from entry header.

```
<?php
/**
 * @package flaton
 */
global $flaton;
?>

<article id="post-<?php the_ID(); ?>" <?php post_class(); ?>>
	<?php if(has_category("projects")): ?>
		<header class="entry-header">
			<?php if( isset( $flaton['single-featured-image'] ) && $flaton['single-featured-image'] ) : ?>
				<?php if( has_post_thumbnail() ) : ?>
					<div class="post-thumb" style ='background-image: url("<?php the_post_thumbnail_url(the_ID,'full'); ?>"); background-position:center; width:100%; padding: 100px 20px;'>
						<?php the_title( '<h1 class="entry-title project-post-title">', '</h1>' ); ?>
					</div>
				<?php endif; ?>
			<?php endif; ?>

			<div class="entry-meta">
				<?php flaton_posted_on(); ?>
			</div><!-- .entry-meta -->
		</header><!-- .entry-header -->

		<div class="entry-content">
			<?php the_content(); ?>
			<?php
				wp_link_pages( array(
					'before' => '<div class="page-links">' . __( 'Pages:', 'flaton' ),
					'after'  => '</div>',
				) );
			?>
		</div><!-- .entry-content -->
	<?php else:?>
	<header class="entry-header">
		<?php the_title( '<h1 class="entry-title">', '</h1>' ); ?>

		<div class="entry-meta">
			<?php flaton_posted_on(); ?>
		</div><!-- .entry-meta -->
	</header><!-- .entry-header -->

	<div class="entry-content">
		<?php if( isset( $flaton['single-featured-image'] ) && $flaton['single-featured-image'] ) : ?>
			<?php if( has_post_thumbnail() ) : ?>
				<div class="post-thumb">
					<?php the_post_thumbnail(); ?>
				</div>
			<?php endif; ?>
		<?php endif; ?>
		<?php the_content(); ?>
		<?php
			wp_link_pages( array(
				'before' => '<div class="page-links">' . __( 'Pages:', 'flaton' ),
				'after'  => '</div>',
			) );
		?>
	</div><!-- .entry-content -->

	<?php endif; ?>

	<footer class="entry-footer">
		<?php flaton_entry_footer(); ?>
	</footer><!-- .entry-footer -->
</article><!-- #post-## -->

```

### Single Before 
```
<?php
/**
 * The template for displaying all single posts.
 *
 * @package flaton
 */

get_header(); ?>

	<div id="primary" class="content-area eleven columns">
		<main id="main" class="site-main" role="main">

		<?php while ( have_posts() ) : the_post(); ?>

			<?php get_template_part( 'content', 'single' ); ?>

			<?php flaton_post_nav(); ?>

			<?php
				// If comments are open or we have at least one comment, load up the comment template
				if ( comments_open() || '0' != get_comments_number() ) :
					comments_template();
				endif;
			?>

		<?php endwhile; // end of the loop. ?>

		</main><!-- #main -->
	</div><!-- #primary -->

<?php get_sidebar(); ?>
<?php get_footer(); ?>
```

### Single After
Once again, it is important we do not change the theme of all the posts so we use an if statement to check if a post has a category project. We then add a div with the id name "secondary" and with the classes: widget-area, five, columns, post-nav (our css class constructed in addition css). Inside our new div, we put our navigation bar. This navigation bar would also be updated with new category headers as they become available.

```
<?php
/**
 * The template for displaying all single posts.
 *
 * @package flaton
 */

get_header(); ?>
	<?php if(has_category("projects")): ?>
		<div id="secondary" class="widget-area five columns post-nav" role="complementary">
			<nav class="browse-projects">
    <h3 class="project-nav-header">Browse Projects</h3>
    <ul class="project-nav">
      <li class="nav-header"><a href="http://sites.middlebury.edu/dla/category/projects/featured-projects/"> FEATURED</a></li>             <li class="nav-header"> DEPARTMENTS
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
		</div><!-- #secondary -->
	<?php endif; ?>

	<div id="primary" class="content-area eleven columns project-post">
		<main id="main" class="site-main" role="main">

		<?php while ( have_posts() ) : the_post(); ?>

			<?php get_template_part( 'content', 'single' ); ?>

			<?php flaton_post_nav(); ?>

			<?php
				// If comments are open or we have at least one comment, load up the comment template
				if ( comments_open() || '0' != get_comments_number() ) :
					comments_template();
				endif;
			?>

		<?php endwhile; // end of the loop. ?>

		</main><!-- #main -->
	</div><!-- #primary -->

<?php get_footer(); ?>
```