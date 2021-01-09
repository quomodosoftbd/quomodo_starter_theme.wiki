```html
<main id="qs__blog__main__container" class="qs__blog__main__container qs__single__page">
	<div class="qs__blog__inner__container">
		<div class="container qs__blog__container">
			<div class="row">
				<div class="col-12">
					<div class="qs__page__content">
						<?php
							while ( have_posts() ) :
								the_post();

								get_template_part( 'template-parts/content', 'page' );

								// If comments are open or we have at least one comment, load up the comment template.
								if ( comments_open() || get_comments_number() ) :
									comments_template();
								endif;

							endwhile; // End of the loop.
						?>
					</div>
				</div>
			</div>
		</div>
	</div>
</main><!-- #main -->
```

```php

### Page Content Template Markup
<?php
/**
 * Template part for displaying page content in page.php
 *
 * @link https://developer.wordpress.org/themes/basics/template-hierarchy/
 *
 * @package Q_Blog_Starter
 */

?>

<article id="post-<?php the_ID(); ?>" <?php post_class(); ?>>

	<div class="qs__page__innter__content">
		<?php
			the_content();

			wp_link_pages(
				array(
					'before' => '<div class="qs__link__pages">' . esc_html__( 'Pages:', 'quomodo_starter_theme_prefix' ),
					'after'  => '</div>',
				)
			);
		?>
	</div><!-- .entry-content -->

	<?php if ( get_edit_post_link() ) : ?>
		<div class="qs__blog__page__edit__area">
			<?php
				edit_post_link(
					sprintf(
						wp_kses(
							/* translators: %s: Name of current post. Only visible to screen readers */
							__( 'Edit <span class="screen-reader-text">%s</span>', 'quomodo_starter_theme_prefix' ),
							array(
								'span' => array(
									'class' => array(),
								),
							)
						),
						wp_kses_post( get_the_title() )
					),
					'<span class="qs__page__edit__link">',
					'</span>'
				);
			?>
		</div><!-- .qs__blog__page__edit__link -->
	<?php endif; ?>
</article><!-- #post-<?php the_ID(); ?> -->