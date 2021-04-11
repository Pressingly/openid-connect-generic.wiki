## Table of Contents

- [Filters](#filters)
    - [openid-connect-generic-alter-request](#openid-connect-generic-alter-request)
    - [openid-connect-generic-login-button-text](#openid-connect-generic-login-button-text)
    - [openid-connect-generic-auth-url](#openid-connect-generic-auth-url)
    - [openid-connect-generic-user-login-test](#openid-connect-generic-user-login-test)
    - [openid-connect-generic-user-creation-test](#openid-connect-generic-user-creation-test)
    - <del>[openid-connect-generic-alter-user-claim](#openid-connect-generic-alter-user-claim)</del>
    - [openid-connect-generic-alter-user-data](#openid-connect-generic-alter-user-data)
    - [openid-connect-generic-settings-fields](#openid-connect-generic-settings-fields)
    - <del>[openid-connect-generic-cookie-redirect-url](#openid-connect-generic-cookie-redirect-url)</del> (deprecated as of 3.8.3)
    - [openid-connect-generic-client-redirect-to](#openid-connect-generic-client-redirect-to)
    - [openid-connect-modify-token-response-before-validation](#openid-connect-modify-token-response-before-validation)
    - [openid-connect-modify-id-token-claim-before-validation](#openid-connect-modify-id-token-claim-before-validation)
- [Actions](#actions)
    - [openid-connect-generic-user-create](#openid-connect-generic-user-create)
    - [openid-connect-generic-user-update](#openid-connect-generic-user-update)
    - [openid-connect-generic-update-user-using-current-claim](#openid-connect-generic-update-user-using-current-claim)
    - [openid-connect-generic-redirect-user-back](#openid-connect-generic-redirect-user-back)
    - [openid-connect-generic-user-logged-in](#openid-connect-generic-user-logged-in)
    - [openid-connect-generic-cron-daily](#openid-connect-generic-cron-daily)
    - [openid-connect-generic-state-not-found](#openid-connect-generic-state-not-found)
    - [openid-connect-generic-state-expired](#openid-connect-generic-state-expired)


## Filters

Filters are WordPress hooks that are used to modify data. The first argument in a filter hook is always expected to be
returned at the end of the hook.

WordPress filters API - [`add_filter()`](https://developer.wordpress.org/reference/functions/add_filter/) and 
[`apply_filters()`](https://developer.wordpress.org/reference/functions/apply_filters/).

Most often you'll only need to use `add_filter()` to hook into this plugin's code.

### `openid-connect-generic-alter-request`

Hooks directly into client before requests are sent to the OpenID Server.

Provides 2 arguments: the request array being sent to the server, and the operation currently being executed by this 
plugin.

Possible operations:

- get-authentication-token
- refresh-token
- get-userinfo

```php
add_filter('openid-connect-generic-alter-request', function( $request, $operation ) {
    if ( $operation == 'get-authentication-token' ) {
        $request['some_key'] = 'modified value';
    }
    
    return $request;
}, 10, 2);
```

### `openid-connect-generic-login-button-text`

Modify the login button text. Default value is `__( 'Login with OpenID Connect' )`.

Provides 1 argument: the current login button text.

```php
add_filter('openid-connect-generic-login-button-text', function( $text ) {
    $text = __('Login to my super cool IDP server');
    
    return $text;
});
```

### `openid-connect-generic-auth-url`

Modify the authentication URL before presented to the user. This is the URL that will send the user to the IDP server 
for login.

Provides 1 argument: the plugin generated URL.

```php
add_filter('openid-connect-generic-auth-url', function( $url ) {
    // Add some custom data to the url.
    $url.= '&my_custom_data=123abc';
    return $url;
}); 
```

### `openid-connect-generic-user-login-test`

Determine whether or not the user should be logged into WordPress.

Provides 2 arguments: the boolean result of the test (default `TRUE`), and the `$user_claim` array from the server.

```php
add_filter('openid-connect-generic-user-login-test', function( $result, $user_claim ) {
    // Don't let Terry login.
    if ( $user_claim['email'] == 'terry@example.com' ) {
        $result = FALSE;
    }
    
    return $result;
}, 10, 2);
```

### `openid-connect-generic-user-creation-test`

Determine whether or not the user should be created. This filter is called when a new user is trying to login and they
do not currently exist within WordPress.

Provides 2 arguments: the boolean result of the test (default `TRUE`), and the `$user_claim` array from the server.

```php
add_filter('', function( $result, $user_claim ) {
    // Don't let anyone from example.com create an account.
    $email_array = explode( '@', $user_claim['email'] );
    if ( $email_array[1] == 'example.com' ) {
        $result = FALSE;
    }
    
    return $result;
}, 10, 2) 
```

### <del>`openid-connect-generic-alter-user-claim`</del>

Modify the `$user_claim` before the plugin builds the `$user_data` array for new user created.

**Deprecated** - This filter is not very useful due to some changes that were added later. Recommend not using this 
filter, and using the `openid-connect-generic-alter-user-data` filter instead. Practically, you can only change the 
user's `first_name` and `last_name` values with this filter, but you could easily do that in 
`openid-connect-generic-alter-user-data` as well. 

Provides 1 argument: the `$user_claim` from the server.

```php
// Not a great example because the hook isn't very useful.
add_filter('openid-connect-generic-alter-user-claim', function( $user_claim ) {
    // Use the beginning of the user's email address as the user's first name. 
    if ( empty( $user_claim['given_name'] ) ) {
        $email_array = explode( '@', $user_claim['email'] );
        $user_claim['given_name'] = $email_array[0];
    }
    
    return $user_claim;
});
```

### `openid-connect-generic-alter-user-data`

Modify a new user's data immediately before the user is created.

Provides 2 arguments: the `$user_data` array that will be sent to `wp_insert_user()`, and the `$user_claim` from the 
server.

```php
add_filter('openid-connect-generic-alter-user-claim', function( $user_data, $user_claim ) {
    // Don't register any user with their real email address. Create a fake internal address.
    if ( !empty( $user_data['user_email'] ) ) {
        $email_array = explode( '@', $user_data['user_email'] );
        $email_array[1] = 'my-fake-domain.co';
        $user_data['user_email'] = implode( '@', $email_array );
    }
    
    return $user_data;
}, 10, 2);
```

### `openid-connect-generic-settings-fields`

For extending the plugin with a new setting field (found on Dashboard > Settings > OpenID Connect Generic) that the site 
administrator can modify. Also useful to alter the existing settings fields.

See `/includes/openid-connect-generic-settings-page.php` for how fields are constructed.

New settings fields will be automatically saved into the wp_option for this plugin's settings, and will be available in 
the `\OpenID_Connect_Generic_Option_Settings` object this plugin uses. 

**Note:** It can be difficult to get a copy of the settings from within other hooks. The easiest way to make use of 
settings in your custom hooks is to call 
`$settings = get_option('openid_connect_generic_settings', array());`.

Provides 1 argument: the existing fields array.

```php
add_filter('openid-connect-generic-settings-fields', function( $fields ) {

    // Modify an existing field's title.
    $fields['endpoint_userinfo']['title'] = __('User information endpoint url');
    
    // Add a new field that is a simple checkbox.
    $fields['block_terry'] = array(
        'title' => __('Block Terry'),
        'description' => __('Prevent Terry from logging in'),
        'type' => 'checkbox',
        'section' => 'authorization_settings',
    );
    
    // A select field that provides options.
    
    $fields['deal_with_terry'] = array(
        'title' => __('Manage Terry'),
        'description' => __('How to deal with Terry when he tries to log in.'),
        'type' => 'select',
        'options' => array(
            'allow' => __('Allow login'),
            'block' => __('Block'),
            'redirect' => __('Redirect'),
        ),
        'section' => 'authorization_settings',
    );
    
    return $fields;
});
```
"Sections" are where your setting appears on the admin settings page. Keys for settings sections:

- client_settings
- user_settings
- authorization_settings
- log_settings

Field types:

- text
- checkbox
- select (requires an array of "options")

### <del>`openid-connect-generic-cookie-redirect-url`</del>

**Deprecated** - This filter should no longer be used as of version 3.8.3, cookies are no longer being set.

<del>
Modify the redirect url stored as a cookie.

Provides 1 argument: `$redirect_url`
</del>
### `openid-connect-generic-client-redirect-to`

Modify the redirect URL stored with the state in a transient.

Provides 1 argument: `$redirect_url`

### `openid-connect-modify-token-response-before-validation`

Modify the token response before validation.

Provides 1 argument: array `$token_response`

### `openid-connect-modify-id-token-claim-before-validation`

Modify the token claim before validation.

Provides 1 argument: array `$id_token_claim`

## Actions

WordPress actions are generic events that other plugins can react to.

Actions API: [`add_action`](https://developer.wordpress.org/reference/functions/add_action/) and [`do_actions`](https://developer.wordpress.org/reference/functions/do_action/)

You'll probably only ever want to use `add_action` when hooking into this plugin.

### `openid-connect-generic-user-create`

React to a new user being created by this plugin.

Provides 2 arguments: the `\WP_User` object that was created, and the `$user_claim` from the IDP server.

```php
add_action('openid-connect-generic-user-create', function( $user, $user_claim ) {
    // Send the user an email when their account is first created.
    wp_mail( 
        $user->user_email,
        __('Welcome to my web zone'),
        "Hi {$user->first_name},\n\nYour account has been created at my cool website.\n\n Enjoy!"
    ); 
}, 10, 2);
``` 

### `openid-connect-generic-user-update`

React to the user being updated after login. This is the event that happens when a user logins and they already exist as 
a user in WordPress, as opposed to a new WordPress user being created.

Provides 1 argument: the user's WordPress user ID.

```php
add_action('openid-connect-generic-user-update', function( $uid ) {
    // Keep track of the number of times the user has logged into the site.
    $login_count = get_user_meta( $uid, 'my-user-login-count', TRUE);
    $login_count += 1;
    add_user_meta( $uid, 'my-user-login-count', $login_count, TRUE);
});
```

### `openid-connect-generic-update-user-using-current-claim`

React to an existing user logging in (after authentication and authorization).

Provides 2 arguments: the `WP_User` object, and the `$user_claim` provided by the IDP server.

```php
add_action('openid-connect-generic-update-user-using-current-claim', function( $user, $user_claim) {
    // Based on some data in the user_claim, modify the user.
    if ( !empty( $user_claim['wp_user_role'] ) ) {
        if ( $user_claim['wp_user_role'] == 'should-be-editor' ) {
            $user->set_role( 'editor' );
        }
    }
}, 10, 2); 
```

### `openid-connect-generic-redirect-user-back`

React to a user being redirected after a successful login. This hook is the last hook that will fire when a user logs 
in. It will only fire if the plugin setting "Redirect Back to Origin Page" is enabled at Dashboard > Settings > 
OpenID Connect Generic. It will fire for both new and existing users.

Provides 2 arguments: the url where the user will be redirected, and the `WP_User` object.

```php
add_action('openid-connect-generic-redirect-user-back', function( $redirect_url, $user ) {
    // Take over the redirection complete. Send users somewhere special based on their capabilities.
    if ( $user->has_cap( 'edit_users' ) ) {
        wp_redirect( admin_url( 'users.php' ) );
        exit();
    }
}, 10, 2); 
```

### `openid-connect-generic-user-logged-in`

Emitted when when user is logged in through OpenId Connect Generic.

Provides 1 argument: `WP_User` $user

```php
add_action('openid-connect-generic-user-logged-in', function( \WP_User $user ) {
    // Notification when an admin user logs in.
    if ( in_array( 'administrator', $user->roles) ) {
        wp_mail( 'me@example.org', "Site Admin Login - {$user->user_login}", "{$user->user_login} has logged into the site with OpenId Connect Generic" );
    }
} );
```

### `openid-connect-generic-state-not-found`

Emitted during user authentication flow when the expected auth state transient does not exist. Does not imply that the state expired. The state may have never existed.

Provides 1 argument: `$state`

### `openid-connect-generic-state-expired`

Emitted during user authentication flow in the scenario that the given state exists, but expired before the auth attempt.

Provides 1 argument: `$state`

### `openid-connect-generic-cron-daily`

Daily cron action. Used by the plugin to cleanup stale data. 
