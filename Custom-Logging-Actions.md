WP Fail2Ban Redux includes a base class that can be extended to create custom logging rules.

## Extending the base class ##

The below example rule is based on [Simple Honeypot](https://gist.github.com/trepmal/9928ab0e023087da8a11) by Kailey Lampert.

	if ( class_exists( 'WP_Fail2Ban_Redux_Base' ) ) {
		class Trepmal_Simple_Honeypot extends WP_Fail2Ban_Redux_Base {

			protected function setup_actions() {
				add_action( 'comment_form_after_fields', array( $this, 'sh_comment_form_after_fields' ) );
				add_action( 'pre_comment_on_post', array( $this, 'sh_pre_comment_on_post' ) );
			}

			public function sh_comment_form_after_fields() {
				$name = 'sh';
				$field = "<span style='display: none; '><input type='text' name='$name' /></span>";
				echo apply_filters( 'honeypot_field', $field, $name );
			}

			public function sh_pre_comment_on_post() {
				if ( isset( $_POST['sh'] ) && ! empty( $_POST['sh'] ) ) {
					$this->openlog( 'simple_honeypot' );
					$this->syslog( 'Bot in the Honeypot' );
					$this->exit( 'simple_honeypot' );
				}
			}
		}

		new Trepmal_Simple_Honeypot;
	}

That's it! One would, of course, need to make sure that either the `wordpress-hard.conf` or `wordpress-soft.conf` filters are updated with the new log message.
