# Setup Instruction v1.8

### Requirements
* PHP Version 7.2+  

### Important Changes and Notes
* This version can be installed on any domain with or without a MOFH host.  
* This version is meant to be independent and can be separated from your reseller account website.  
* If you chose to enable domain selection, ensure the credentials are set (see below).  

### Installation
1. Download the project source and extract it to the root directory of the site domain.  
2. Edit the config file (`sys-auth/app/config.php`). See #configuration.  
3. If you chose to enable domain selection, see #multisite.

### Configuration
The new configuration file has groups of settings. This will be in bold.  

**sys**
* `debug_mode`: bool, shows error message intended for troubleshooting.  
* `color_scheme`: string, defines the color for elements like buttons.  
* `cpanel_url`: string, defines the control panel URL for login.  
* `enable_login_form`: bool, enables/disables the login form.  
* `enable_signup_form`: bool, enables/disables the signup form.  
* `enable_domain_selector`: bool, enables/disables the domain selection during signup.  
* `domain_selection`: array, list of domains to choose from when signing up.  
* `accept_request_from_other_logged`: bool, if set to true, signup request from other LOGGED installation will be rejected.  
* **feature**
	* `remember_username`: bool, enables/disables login page remember username feature.
	* `language_selector`: bool, enables/disables login page language selector feature.
	
**company**
* `name`: string, your company name.
* `logo`: string (url), your company logo (image).
* `logo_type`: string ('text'|'image'), defines the logo type.
* `slogan`:  string, your company slogan.
* `main_domain`: string, your main website.
* `favicon`: string (url), favicon URL.
* `contact_email`: string (email), where users sends contact email.
* `report_abuse_email`: string (email), where users report abuse.