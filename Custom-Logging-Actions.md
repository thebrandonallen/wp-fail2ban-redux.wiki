WP Fail2Ban Redux includes a log class whose methods can be to create custom logging rules.

## Using the `WP_Fail2Ban_Redux_Log` class to create custom rules ##

The below example rule is based on [Simple Honeypot](https://gist.github.com/trepmal/9928ab0e023087da8a11) by Kailey Lampert.

	<?php

	// Make sure the base class is loaded.
	if ( class_exists( 'WP_Fail2Ban_Redux_Log' ) ) {

		function sh_comment_form_after_fields() {
			$field = '<span style="display: none;"><input type="text" name="sh" /></span>';
			echo apply_filters( 'honeypot_field', $field, $name );
		}
		add_action( 'comment_form_after_fields', 'sh_comment_form_after_fields' );

		function sh_pre_comment_on_post() {
			if ( isset( $_POST['sh'] ) && ! empty( $_POST['sh'] ) ) {
				WP_Fail2Ban_Redux_Log::openlog( 'simple_honeypot' );
				WP_Fail2Ban_Redux_Log::syslog( 'Bot in the Honeypot' );
				WP_Fail2Ban_Redux_Log::_exit( 'simple_honeypot' );
			}
		}
		add_action( 'pre_comment_on_post', 'sh_pre_comment_on_post' );
	}

That's it! One would, of course, need to make sure that either the `wordpress-hard.conf` or `wordpress-soft.conf` filters are updated with the new log message.
