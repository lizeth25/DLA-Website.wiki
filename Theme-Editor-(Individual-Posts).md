### Note 
This is the theme editor, so whenever making any changes made here, make sure your syntax is correct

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