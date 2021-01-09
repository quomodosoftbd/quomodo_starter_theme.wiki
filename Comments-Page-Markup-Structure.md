```html
<?php
/**
 * The template for displaying comments
 *
 * This is the template that displays the area of the page that contains both the current comments
 * and the comment form.
 *
 * @link https://developer.wordpress.org/themes/basics/template-hierarchy/
 *
 * @package Q_Blog_Starter
 */

/*
 * If the current post is protected by a password and
 * the visitor has not yet entered the password we will
 * return early without loading the comments.
 */
if ( post_password_required() ) {
	return;
}
?>

<div class="qs__blog__comments__container"> <!-- Comments Container Start -->

	<div id="qs__blog__comments" class="qs__blog__comments__area"> <!-- Comments Area Start -->

		<?php if ( have_comments() ) : // Check for have_comments(). ?>
			<div class="qs__blog__comments__header"><!-- Comments Header -->
				<h3 class="qs__blog__comments__title">
					<?php
						$quomodo_starter_theme_prefix_comment_count = get_comments_number();
						if ( '1' === $quomodo_starter_theme_prefix_comment_count ) {
							printf(
								esc_html__( 'One thought on &ldquo;%1$s&rdquo;', 'quomodo_starter_theme_prefix' ),
								'<span>' . wp_kses_post( get_the_title() ) . '</span>'
							);
						} else {
							printf(
								esc_html( _nx( '%1$s thought on &ldquo;%2$s&rdquo;', '%1$s thoughts on &ldquo;%2$s&rdquo;', $quomodo_starter_theme_prefix_comment_count, 'comments title', 'quomodo_starter_theme_prefix' ) ),
								number_format_i18n( $quomodo_starter_theme_prefix_comment_count ), // phpcs:ignore WordPress.Security.EscapeOutput.OutputNotEscaped
								'<span>' . wp_kses_post( get_the_title() ) . '</span>'
							);
						}
					?>
				</h3>
			</div><!-- Comments Header End -->
			
			<div class="qs__blog__comments__pagination">
				<?php the_comments_navigation(); ?>
			</div>

			<div class="qs__blog__comments__lists__area"><!-- Comments list Area Start -->
				<div class="qs__blog__comments__list"><!-- Comments list Start -->
					<?php
						wp_list_comments(
							array(
								'style'      => 'div',
								'short_ping' => true,
								'walker'     => new quomodo_starter_theme_prefix_Custom_Walker_Comment(),
							)
						);
					?>
				</div><!-- Comments list End -->
			</div><!-- Comments list Area End -->

			<div class="qs__blog__comments__pagination">
				<?php the_comments_navigation(); ?>
			</div>
			
			<div class="qs__blog__colse__comment">
				<?php if ( ! comments_open() ) : ?>
					<p class="qs__block__no__comments__msg"><?php esc_html_e( 'Comments are closed.', 'quomodo_starter_theme_prefix' ); ?></p>
				<?php endif; ?>
			</div>

		<?php endif; // Check for have_comments(). ?>

		<div class="qs__blog__comment__form">
			<?php comment_form(); ?>
		</div>
		
	</div> <!-- Comments Area Start -->
</div> <!-- Comments Container Start -->
```
```php
<?php


class quomodo_starter_theme_prefix_Custom_Walker_Comment extends Walker_Comment {




 
    /**
     * Outputs a comment in the HTML5 format.
     *
     * @see wp_list_comments()
     *
     * @param WP_Comment $comment Comment to display.
     * @param int        $depth   Depth of the current comment.
     * @param array      $args    An array of arguments.
     */
    
    protected function html5_comment( $comment, $depth, $args ) {
 
        $tag = ( 'div' === $args['style'] ) ? 'div' : 'li';
 
        ?>
        <<?php echo $tag; ?> id="qs__post__comment__item__<?php comment_ID(); ?>" <?php comment_class( $this->has_children ? 'qs__post__comment__item qs__post__parent__comment' : 'qs__post__comment__item', $comment ); ?>>
            <div id="qs__post__comment__body-<?php comment_ID(); ?>" class="qs__post__comment__body"> <!-- .qs__post__comment__body -->
                <div class="qs__post__comment__meta"><!-- .qs__post__comment__meta -->
                    <div class="qs__post__comment__author qs__post__comment__vcard"><!-- .qs__post__comment__author -->
                        <?php
                        $comment_author_link = get_comment_author_link( $comment );
                        $comment_author_url  = get_comment_author_url( $comment );
                        $comment_author      = get_comment_author( $comment );
                        $avatar              = get_avatar( $comment, $args['avatar_size'] );
                        if ( 0 != $args['avatar_size'] ) {
                            if ( empty( $comment_author_url ) ) {
                                echo $avatar;
                            } else {
                                printf( '<a href="%s" rel="external nofollow" class="url">', $comment_author_url );
                                echo $avatar;
                            }
                        }
 
                        if ( ! empty( $comment_author_url ) ) {
                            echo '</a>';
                        }

                        printf(
                            /* translators: %s: comment author link */
                            wp_kses(
                                __( '%s <span class="screen-reader-text says">says:</span>', 'quomodo_starter_theme_prefix' ),
                                array(
                                    'span' => array(
                                        'class' => array(),
                                    ),
                                )
                            ),
                            '<b class="fn">' . get_comment_author_link( $comment ) . '</b>'
                        );
                        ?>
                    </div><!-- .qs__post__comment__author -->
 
                    <div class="qs__post__comment__metadata">
                        <a href="<?php echo esc_url( get_comment_link( $comment, $args ) ); ?>">
                            <?php
                                /* translators: 1: comment date, 2: comment time */
                                $comment_timestamp = sprintf( __( '%1$s at %2$s', 'quomodo_starter_theme_prefix' ), get_comment_date( '', $comment ), get_comment_time() );
                            ?>
                            <time datetime="<?php comment_time( 'c' ); ?>" title="<?php echo $comment_timestamp; ?>">
                                <?php echo $comment_timestamp; ?>
                            </time>
                        </a>
                        <?php
                            $edit_comment_icon = 'icon';
                            edit_comment_link( __( 'Edit', 'quomodo_starter_theme_prefix' ), '<span class="qs__post__comment__edit__link__sep">&mdash;</span> <span class="qs__post__comment__edit__link">' . $edit_comment_icon, '</span>' );
                        ?>
                    </div><!-- .qs__post__comment__metadata -->
 
                    <?php if ( '0' == $comment->comment_approved ) : ?>
                        <p class="qs__post__comment__awaiting__moderation"><?php esc_html__e( 'Your comment is awaiting moderation.', 'quomodo_starter_theme_prefix' ); ?></p>
                    <?php endif; ?>

                </div><!-- .qs__post__comment__meta -->
 
                <div class="qs__post__comment__content">
                    <?php comment_text(); ?>
                </div><!-- .qs__post__comment__content -->
 
            </div><!-- .qs__post__comment__body -->
 
            <?php
                comment_reply_link(
                    array_merge(
                        $args,
                        array(
                            'add_below' => 'qs__post__comment__body',
                            'depth'     => $depth,
                            'max_depth' => $args['max_depth'],
                            'before'    => '<div class="qs__post__comment__reply">',
                            'after'     => '</div>',
                        )
                    )
                );
            ?>
        <?php
    }
}