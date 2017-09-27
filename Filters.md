WP Fail2Ban Redux has a number of filters available to customize it behavior.

## `wp_fail2ban_redux_block_user_enumeration` ##
This filter is used to block user enumeration attempts, and is passed `false` by default. Attackers use enumeration in hopes of discovering valid usernames to brute-force.

*Note: This should only be used if pretty permalinks are enabled. Otherwise, anyone who visits an author page runs the risk of being blocked.*

Example usage:

	// Block user enumeration attempts.
	add_filter( 'wp_fail2ban_redux_block_user_enumeration', '__return_true' );

Enumeration attempts will result in the following line added to the system log:
`Blocked user enumeration attempt from 192.168.1.1`

## `wp_fail2ban_redux_blocked_users` ##
This filter passes an empty array by default. In this scenario, no further processing will occur. Blocking certain users is as simple as returning an array of usernames to block.

*Note: As of WP 4.4, this could also mean that an email address will be passed as a username. In general, one would only be returning an array of usernames, but targeted attacks may result in authentication attempts using an email address.*

Example usage:

	// Block authentication attempts against the 'admin' user.
	function my_wp_fail2ban_redux_blocked_users( $usernames ) {
		return array(
			'admin',
		);
	}
	add_filter( 'wp_fail2ban_redux_blocked_users', 'my_wp_fail2ban_redux_blocked_users' );

A match will result in the following line added to the system log:
`Blocked authentication attempt for 'admin' from 192.168.1.1`

## `wp_fail2ban_redux_blocked_users_not_in` ##
This filter is a companion to `wp_fail2ban_redux_blocked_users`. *WP fail2ban* uses regular expressions to block usernames. Most will only need to pass an inclusive pattern (ie. - `^(admin|unicorn)$`). But, exclusive patterns are also possible. This is especially useful in cases of known, stagnant, user lists. This filter is passed `false` by default.

Example usage (based on the `wp_fail2ban_redux_blocked_users` example):

	// Block authentication attempts not against the 'admin' user.
	add_filter( 'wp_fail2ban_redux_blocked_users_not_in', '__return_true' );

A match will result in the following line added to the system log:
`Blocked authentication attempt for 'admin' from 192.168.1.1`

## `wp_fail2ban_redux_exit_message` ##
This filter is used to customize the `$message` parameter passed to `wp_die()` when `_exit()` is called. This filter is also passed an optional parameter, `$action`, that allows customization based on the current logging action being taken.

Example usage:

	// Customize the `_exit()` message.
	function my_wp_fail2ban_redux_exit_message( $message, $action ) {
		if ( 'user_enumeration' === $action ) {
			$message = "Don't do that! User enumeration is not allowed.";
		}
		return $message;
	}
	add_filter( 'wp_fail2ban_redux_exit_message', 'my_wp_fail2ban_redux_exit_message', 10, 2 );

## `wp_fail2ban_redux_exit_title` ##
This filter is used to customize the `$title` parameter passed to `wp_die()` when `_exit()` is called. This filter is also passed an optional parameter, `$action`, that allows customization based on the current logging action being taken.

Example usage:

	// Customize the `_exit()` page title.
	function my_wp_fail2ban_redux_exit_title( $title, $action ) {
		if ( 'user_enumeration' === $action ) {
			$title = "Don't do that!";
		}
		return $title;
	}
	add_filter( 'wp_fail2ban_redux_exit_title', 'my_wp_fail2ban_redux_exit_title', 10, 2 );

## `wp_fail2ban_redux_exit_wp_die_args` ##
This filter is used to customize the `$args` parameter of `wp_die()` when `_exit()` is called. This filter is also passed an optional parameter, `$action`, that allows customization based on the current logging action being taken.

Example usage:

	// Customize the `wp_die()` arguments.
	function my_wp_fail2ban_redux_exit_wp_die_args( $args, $action ) {
		if ( 'user_enumeration' === $action ) {
			$args = array(
				'response' => 404,
			);
		}
		return $args;
	}
	add_filter( 'wp_fail2ban_redux_exit_wp_die_args', 'my_wp_fail2ban_redux_exit_wp_die_args', 10, 2 );


## `wp_fail2ban_redux_log_pingbacks` ##
This filter is used to log pingback requests, and is passed `false` by default.

Example usage:

	// Log pingback requests.
	add_filter( 'wp_fail2ban_redux_log_pingbacks', '__return_true' );

Enumeration attempts will result in the following line added to the system log:
`Pingback requested for 'http://example.com/the-page-being-pinged/' from 192.168.1.1'`

## `wp_fail2ban_redux_log_spam_comments` ##
This filter is used to log spammed comment events, and is passed `false` by default.

Example usage:

	// Log spammed comments.
	add_filter( 'wp_fail2ban_redux_log_spam_comments', '__return_true' );

Enumeration attempts will result in the following line added to the system log:
`Spammed comment from 192.168.1.1`

## `wp_fail2ban_redux_openlog_indent` ##
This filter is used to customize the `$indent` argument passed to `openlog()`. This filter passes `wp(example.com)` by default, where 'example.com' is the actual `HTTP_HOST` environment variable. To remain compatible with the Fail2Ban filters recommended by this plugin and *WP fail2ban*, the 'wp' prefix should be retained. This filter is also passed an optional parameter, `$action`, that allows customization based on the current logging action being taken.

[See PHP's openlog() documentation](https://secure.php.net/manual/function.openlog.php)

Example usage:

	// Customize the openlog() $indent parameter.
	function my_wp_fail2ban_redux_openlog_indent( $indent ) {
		return 'wp(shortname)';
	}
	add_filter( 'wp_fail2ban_redux_openlog_indent', 'my_wp_fail2ban_redux_openlog_indent' );

## `wp_fail2ban_redux_openlog_option` ##
This filter is used to customize the `$option` argument passed to `openlog()`. This filter passes `LOG_NDELAY|LOG_PID` by default. This filter is also passed an optional parameter, `$action`, that allows customization based on the current logging action being taken.

[See PHP's openlog() documentation](https://secure.php.net/manual/function.openlog.php)

Example usage:

	// Customize the openlog() $option parameter.
	function my_wp_fail2ban_redux_openlog_option( $option ) {
		return LOG_CONS|LOG_NDELAY|LOG_PID;
	}
	add_filter( 'wp_fail2ban_redux_openlog_option', 'my_wp_fail2ban_redux_openlog_option' );

## `wp_fail2ban_redux_openlog_facility` ##
This filter is used to customize the `$facility` argument passed to `openlog()`. This filter passes `LOG_AUTH` by default. This filter is also passed an optional parameter, `$action`, that allows customization based on the current logging action being taken. The `$action` parameter is particularly helpful here, as some logging events pass a value other than `LOG_AUTH`.

[See PHP's openlog() documentation](https://secure.php.net/manual/function.openlog.php)

Example usage:

	// Customize the openlog() $facility parameter.
	function my_wp_fail2ban_redux_openlog_facility( $facility, $action ) {
		if ( 'wp_login_failed' === $action ) {
			$facility = LOG_AUTHPRIV;
		}
		return $facility;
	}
	add_filter( 'wp_fail2ban_redux_openlog_facility', 'my_wp_fail2ban_redux_openlog_facility', 10, 2 );

## `wp_fail2ban_redux_syslog_priority` ##
This filter is used to customize the `$priority` argument passed to `syslog()`. This filter passes `LOG_NOTICE` by default.

[See PHP's syslog() documentation](https://secure.php.net/manual/function.syslog.php)

Example usage:

	// Customize the syslog() $priority parameter.
	function my_wp_fail2ban_redux_syslog_priority( $priority ) {
		return LOG_ALERT;
	}
	add_filter( 'wp_fail2ban_redux_syslog_priority', 'my_wp_fail2ban_redux_syslog_priority', 10, 2 );
