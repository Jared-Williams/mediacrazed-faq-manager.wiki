To add the ability to Drag and Drop the FAQs, you need to install the [Simple Page Ordering plugin](https://wordpress.org/plugins/simple-page-ordering/) from 10up.

Once activated, add this code to the `functions.php`

    /**
     * Customize Coaches Order
     * 
     * @author Bill Erickson
     * @link http://www.billerickson.net/customize-the-wordpress-query/
     * @param object $query data
     *
     */
    function be_coaches_query( $query ) {
    	
	    if( $query->is_main_query() && !is_admin() && is_post_type_archive( 'mc_faq_post_type' ) ) {
		    $query->set( 'orderby', 'menu_order' );
		    $query->set( 'order', 'ASC' );
		    $query->set( 'posts_per_page', '-1' );
	    }

    }

    add_action( 'pre_get_posts', 'be_coaches_query' );