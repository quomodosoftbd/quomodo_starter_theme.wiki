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