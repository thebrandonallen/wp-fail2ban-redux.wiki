## `wp_fail2ban_redux_loaded` ##
This action fires immediately WP Fail2Ban Redux is loaded. You can use this action to bootstrap custom logging actions.

Example usage:

	// Load only after WP Fail2Ban Redux is loaded.
	function my_wp_fail2ban_redux_init() {
		// Do something fun here or add dependent actions.
	}
	add_action( 'wp_fail2ban_redux_loaded', 'my_wp_fail2ban_redux_init' );

## `wp_fail2ban_redux_exit` ##
This action fires before WP Fail2Ban Redux call `exit()`. This action can be used to return an HTTP headers other than the default.

Example usage:

	// Returns a 404 header on user enumeration attempts.
	function my_wp_fail2ban_redux_exit( $action ) {
		if ( 'user_enumeration' === $action ) {
			ob_end_clean();
			header( 'HTTP/1.1 404 Not Found' );
			header( 'Content-Type: text/plain' );
			exit();
		}
	}
	add_action( 'wp_fail2ban_redux_exit', 'my_wp_fail2ban_redux_exit' );
