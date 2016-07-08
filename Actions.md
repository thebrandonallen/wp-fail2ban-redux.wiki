# Actions #
WP Fail2Ban Redux currently has one action available.

## `wp_fail2ban_redux_exit` ##
This action fires before WP Fail2Ban Redux call `exit()`. This action can be used to return an HTTP headers other than the default.

Example usage:

	// Returns a 404 header on user enumeration attempts.
	function my_wp_fail2ban_redux_exit( $action ) {
		if ( 'redirect_canonical' === $action ) {
			ob_end_clean();
			header( 'HTTP/1.1 404 Not Found' );
			header( 'Content-Type: text/plain' );
			exit();
		}
	}
	add_action( 'wp_fail2ban_redux_exit', 'my_wp_fail2ban_redux_exit' );
