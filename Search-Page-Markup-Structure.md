```html
<main id="qs__blog__main__container" class="qs__blog__main__container qs__blog"><!-- Main Container Start -->
    <div class="qs__blog__inner__container"><!-- Innter Container Start -->
        <div class="container qs__blog__container"><!-- Inner Blog Container Start -->

            <div class="row"><!-- Inner Header Row -->
                <div class="col-xs-12"><!-- Inner Header Column -->
                    <div class="qs__page__inner__header qs__search"><!-- Inner Header -->
                        <h3 class="qs__inner__header__title">
                            ```php
<?php
                                /* translators: %s: search query. */
                                printf( esc_html__( 'Search Results for: %s', 'quomodo_starter_theme_prefix' ), '<span>' . get_search_query() . '</span>' );
                            ?>
```
                        </h3>
                    </div><!-- Inner Header End -->
                </div><!-- Inner Header Columns End -->
            </div><!-- Inner Header Row End-->

            <div class="row"><!-- Main Row Start -->

                <div class="col-8 qs__blog__archives"><!-- Content Column Start -->

                    <div class="qs__blog__content">

                    </div>

                    <div class="qs__blog__posts__pagination">

                    </div>

                </div>

                <div class="col-4 qs__blog__sidebar"><!-- Widget Column Start -->
                    <aside class="qs__blog__widget__area">
                        <?php get_sidebar(); ?>
                    </aside>
                </div><!-- Widget Column End -->

            </div><!-- Main Row End -->
        </div><!-- Inner Blog Container End -->
    </div><!-- Innter Container End -->

</main><!-- Main Container End -->
```