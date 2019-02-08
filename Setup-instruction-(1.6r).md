# Version 1.6r (Release)

What has changed since 1.6b?

A lot actually, including :

*   JavaScript validation before submit
*   Cleaner and valid HTML (Checked againts W3C)
*   More customization options

And many more.

# Requirements
*   PHP version >= 7.0

# Notice
There's an update on how the system behave.  
Previously, entering a custom cPanel URL on `cpanel_url` key will effect the Login and Signup.  
The key `cpanel_url` has been renamed to `login_cpanel_url` and will only effect the Login page.  
The signup target MUST be where the script is installed (Ex. if the script is installed on `test.com`, then signup may only target `order.test.com` or `securesignup.net`. This is due to limitations from the MOFH system itself.).

# Installation (Quick)

1.  Get the release [here](https://github.com/PlanetGamingGG/myownfreehost-project-logged/archive/1.6r.zip).
2.  Edit the config file on `/sys-auth/app/config.php`
3.  Upload the all file to your server
4.  Navigate to [http://your_domain/auth/login.php](http://your_domain/auth/login.php) to test the login.

# Installation (Custom)

Only use this section if you had an exsisting site or if you wanted to change install location.

First, check if you had an `.htacces` file on the root folder.  
If you do, please make sure the `RewriteEngine` is set to `On` and add the following line (Preferably at the top, before the router for your site if you had any) :  
`RewriteRule ^auth/(.*)?$ /sys-auth/$1 [NC,L]`  
Thecode above will redirect all request to `/auth` to the directory `sys-auth`.  
Please note that accessing `/sys-auth` directly will cause an error of 403.

To change the install path, change the htaccess code like this :  
`RewriteRule ^{CUSTOM_PATH}/(.*)?$ /sys-auth/$1 [NC,L]`  
Change {CUSTOM_PATH} to the path you want to install to.  
After changing the path, edit the config (/sys-auth/app/config.php) dl_install_path option.  
Set it to your custom path and remember the front slash (`/`).

Edit the config file at `/sys-auth/app/config.php`.  
Once done, upload it yo your server and navigate to where you've installed the script.

# FAQ :

*   Can I access this from `/sys-auth`?  
    **No.**
*   Can I change the text on the page?  
    **Yes, go to `/sys-auth/<FILE>` and edit it.**
*   Where can I find the uncompiled JavaScript?  
    **`/sys-auth/app/backup`**
*   Can I remove the backup folder on /sys-auth/app ?  
    **Yes you can**
*   Can I change the config file name?  
    **Nope**
*   Can I change the variable name?  
    **Not recommended.. No.**
*   What happens if I modify the code below the warning?  
    **In case of any problems, no support will be provided.**
*   Example config?
    	```$config = [

		# Domain-Level Install Path
		# From the URL path (Not folder path), where is the "app" folder located?
		# Do not include the "app" directory and trailing slash. Example : "/auth" OR "/path1/path2"
		'dl_install_path' => '/auth',

		# Enter your company name
		'company_name' => 'Planet Cloud Hosting',
		# Set to "true" if your site has a valid SSL certificate. Use "false" otherwise
		'use_https' => false,
		# Enter your Logo URL. Relative URL is possible
		'logo' => 'https://image.ibb.co/hj4W7G/logo.png',
		# Where to send abuse email?
		'abuse_email' => 'planet.devnetwork@gmail.com',
		# Where to send contact email? NOTE : THIS EMAIL MUST BE ACTIVELY MONITORED ACCORDING TO THE PRIVACY POLICY.
		'contact_email' => 'planet.devnetwork@gmail.com',
		# Main site URL with protocol
		'main_site' => 'http://planetcloudhosting.cf',

		# What colors to use for elements like Buttons?
		'site_theme_color' => 'blue',

		# You can define page titles here
		'titles' => [
			'login_page' => 'Login to your account',
			'signup_page' => 'Register an account',
			'terms_page' => 'Terms of Service',
			'privacy_page' => 'Privacy Policy',
			'creating_account_page' => 'Creating your account, Please wait...'
		],

		# You can define page message (Shown below logo) here
		'message' => [
			'login_page' => 'Login to your account',
			'signup_page' => 'Register an account',
			'terms_page' => 'Terms of Service',
			'privacy_page' => 'Privacy Policy',
			'creating_account_page' => 'Creating your account...'
		],

		# You can define text on buttons
		'buttons' => [
			'login_button' => 'SIGN IN',
			'register_button' => 'SIGN UP'
		],

		# This script assumes the cPanel is located on the same domain where this script is installed.
		# The cPanel URL must not include the "cpanel" subdomain. Example : "xyz.com"
	    # IMPORTANT : THIS WILL ONLY APPLY TO THE LOGIN PAGE. 
	    # SIGNUP MUST BE TO THE SAME DOMAIN WHERE THIS IS INSTALLED (Requirements by MOFH).
		# Please uncomment the line below to define the cPanel URL
		'login_cpanel_url' => 'planetcloudhosting.cf',
	];```

# What files does what?
Note :  
`*` indicates a wildcard.  
`ROOT` means the directory root where project is installed.

*   `ROOT/signup.php` - does the actual signup.  
    You can add hooks/code here to log the signup or do something else
*   `ROOT/sys-auth/app/config.php` - The configuration file, a.k.a. The Core.
*   `ROOT/sys-auth/app/backup/*` - Backup of the site content, configs and JS. Just in case.
*   `ROOT/sys-auth/app/*.class.php` - A class file. Probably required to run some parts of the system.
*   `ROOT/sys-auth/assets/*` - The assets for the site such as JavaScript or CSS.
*   `ROOT/sys-auth/*.php` - A page on the system where user can interact with.
*   `ROOT/sys-auth/*.content` - A raw and placeholdered long text for pages like Terms or Privacy.

# Screenshots : 
![Login 1](https://image.ibb.co/fpEybU/image.png)
![Login with error](https://i.ibb.co/g3KjZXs/image.png)
![Signup 1](https://image.ibb.co/c9u6wU/image.png)
![Signup with error](https://i.ibb.co/SxKxyH2/image.png)
![Signup demo valid subdomain](https://i.ibb.co/HKdDdK1/image.png)
![Signup demo too long subdomain](https://i.ibb.co/tzK4R5Z/image.png)
![Signup demo invalid subdomain](https://i.ibb.co/3kpBbVm/image.png)