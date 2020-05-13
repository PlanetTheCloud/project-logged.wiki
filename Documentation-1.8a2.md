# Project LOGGED v1.8 Alpha 2

**Note: This documentation is aimed at our Beta Testers.**

## Configuration file
### SYS
- `show_credits`: Not implemented.
- `force_https`: Not implemented.
- `color_scheme`: (string) Change the colour of buttons and other UI elements.
- `cpanel_url`: (string) cPanel URL for login.
- `domain_name`: (string) Your main site URL.
- `enable_login_form`: (bool) Enable/disable the login form.
- `enable_signup_form`: (bool) Enable/disable the signup form.
- `enable_domain_selector`: (bool) Enable/disable the domain selector.
- `enable_token_generation`: (bool) Enable/disable the token generation.
- `domain_selection`: (array) List of all domain selection with information on how to communicate with them. Structure:
```
'{SITE DOMAIN}' => [
     'domain' => '{SITE DOMAIN}',
     'protocol' => '{SITE PROTOCOL}',
     'identifier' => '{IDENTIFIER}',
     'key' => '{KEY}',
 ]
```