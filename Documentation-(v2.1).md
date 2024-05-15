# Introduction
Project LOGGED is the simplest setup-and-forget login and signup (authentication) template for your MOFH website. Easy to install and configure, robust security, and little to none maintenance needed. This version, v2.1, also brings a lot of improvements to the existing multi site system, added custom domain feature, and also translation support. ~~and custom captcha (soon).~~  

# LOGGED v2.1.x Notice:
To upgrade to version v2.1.x, please refer to https://github.com/PlanetTheCloud/project-logged/wiki/Upgrade-Guide-(v2.1)

# Important Changes
Here are the list of changes that may affect interactions outside Project LOGGED:
* Terms of Service and Privacy Policy page have been moved from `/auth/read/<page>` to `/auth/<page>`.
* If you previously added custom hooks or functions, you will need to add it to `/sys-auth/app/bootstrap.php`.
* It is recommended to add custom hooks or functions at the end of the file.
* If you previously added custom classes, it will now be automatically loaded if added to `/sys-auth/app/classes`.
* If you previously added custom hooks or functions per pages, please check the [Structure section](#structure).

# Requirements
* PHP version 7.4 or later (PHP version 8.0+ is recommended).
* Apache or NGINX with .htaccess parser.
* For NGINX, see [NGINX section](#nginx)

# Installation
1. Download the [latest release](https://github.com/PlanetTheCloud/project-logged/releases).
2. Make sure to remove the `index.php` and `.htaccess` file from the zip to avoid accidentally replacing existing files in the root folder.
3. Extract the files to the **root folder** of the domain (such as `htdocs`, `www`, `var_html`, etc.).
4. LOGGED is not meant to run in a subfolder. All LOGGED's file are contained inside `sys-auth` and will not interfere with your website.
5. If you removed the `.htaccess` before, make sure to edit YOUR `.htaccess` and add LOGGED's at **the very beginning** of the file.
6. Edit the configuration files at `/sys-auth/app-config`. See the explaination below for details.

# Config
Configuration files are located under `/sys-auth/config` and serve as the only file needed to be edited for normal installation. By default, you will find two configuration file: `system.php` and `branding.php`. It should be self-explainatory but if needed, please refer to the [details below](#system-configurations).  
**NOTE:** LOGGED's configuration are cached for performance reason. The first load of LOGGED will always return an error if the configuration has not been cached yet. **A simple refresh will fix the problem**. If you change the settings but it is not reflected, **enable the development mode and then refresh**. Ensure the changes are reflected and then turn the development mode off.

# Error Codes
Here are the list of error codes that could be shown to the user:
* `HA010`: MOFH Configuration error  
This error occurs when MOFH is unable to create an account due to an incorrect cPanel url or incorrect domain extension (See [system configurations](#system-configurations)).

# Translation
Translation file must be placed inside the `/sys-auth/language` folder. The naming format is as follows: `<language_code>.lang.json`. You can find the template language to translate in the same folder. After adding the translation file, edit the system configuration and change the language to the language code as is in the file. Do note that it is possible to have partial translation. The missing translation will show up as English.
**NOTE:** The error, maintenance, terms of service, and privacy policy, must be manually translated.  
The error and maintenace page can be found at `/sys-auth/pages`, their file names are `error.php` and `maintenance.php` respectively.  
The terms of service and privacy policy page can be found at `/sys-auth/pages/components`, their file names are `contents.tos.php` and `contents.privacy.php` respectively.

# Structure
v2.1 introduces a new structure that separates the view from logic. It closely resembles the MVC model and should be treated as such. If you wish to add a new page, you will need to add it as **routes** in the `/sys-auth/app/routes` folder. The route name will be based on the file name. For example if you add `hello.php`, then it will be accessible from `hosting.com/auth/hello`. If you require LOGGED's processing and security features, add the following code. See the other files in the routes folder to get an idea of how it works.
```php
# Load all the required files and functionalities
require __DIR__ . '/../app/bootstrap.php';

# Set page parameters
Page::setParameters([
    'title' => 'PAGE TITLE',
    'file' => 'VIEW FILE PATH'
]);

# Deliver translation for Javascript
Page::deliverTranslations([
    // Put translations key here
]);

# Display the page
Page::render();
```
The views are stored in `/sys-auth/app/pages`. By default all views will use the `main.php` layout. This can be changed by the `layout` parameter in Page's `setParameter` function.  

# Lifecycle
All request that came through `hosting.com/auth/*` are caught and matched against the files present in the `routes` folder. If there's a matching file, it will be processed and LOGGED's initialization will begin. LOGGED will load all the required file and checks, after that the page is parsed, and the view will be loaded from `views` folder. API interactions are sent to `/sys-auth/api` folder with the same matching system as the routes.  

# Configurations
Below are the detailed explaination for the configuration options.

## System Configurations
* `development_mode`: bool
Development Mode adds more context information to the response and could expose sensitive or critical information.
Will always re-caches the configuration. Will show error details to the user. **DISABLE ON PRODUCTION!**
* `maintenance_mode`: bool  
Denies entry to the site without the correct key supplied as a GET parameter. See below.
* `maintenance_key`: bool  
The key to enter the site while under maintenance. Append the key to the GET parameter (ex. example.com?KEY_HERE).
* `lockdown_mode`: bool  
Disables all API access. Meant to be used during an attack. Logins will still work, but all state-changing operations are blocked.  
* `language`: string  
A 2-letter language identifier. See [Translations](#translation).
* `use_https`: bool  
If enabled, the site will try to redirect to the https version.
* `cpanel_url`: string  
MOFH cPanel domain without the protocol or trailing slash.
* `domain_selection`: array  
List of domains to show at signup as subdomain options. The domains must be a valid reseller domain at MOFH.
* `blacklisted_tld`: array  
List of Top Level Domains to blacklist. By default `.tk` and `.de` are blacklisted by MOFH.
* `default_plan`: string  
Your default plan name (you can find this in your Admin Panel).
* `features`: array  
Enables/disables specific optional features.

## Branding Configurations
* `name`: string
Your company's name
* `logo`: string (optional)
Path to your company's logo, can also be a link/URL.
* `logo_type`: string
If set to `string`, it will show the logo as text. If set to `image`, it will show the logo as an image.
* `slogan`: string
Your company's slogan
* `main_website`: string
Your company's main website link
* `favicon`: string
Your company's favicon
* `accent_color`: string
Defines color for elements such as buttons. Try some common colors like `blue`, or `red`, or `pink`, etc.
* `background_color`: string
Gradient background color, which can be customized by editing `/sys-auth/assets/colors.css`. Available colors: `default`, `mixmatch`, `sakura`, `purplefog`, `redcode`
* `contact_email`: string
This shows up in Terms and Condition or Privacy Policy Page.
* `report_abuse_email`: string
This shows up in Terms and Condition or Privacy Policy Page.

# Security 
Security is LOGGED's number one priority. If you have any valid concerns about security, please open an issue.

# NGiNX
To use LOGGED on NGiNX servers, please read [this comment](https://github.com/PlanetTheCloud/project-logged/issues/24#issuecomment-1529035805).

# Screenshots
![image](https://github.com/PlanetTheCloud/project-logged/assets/35788716/83e20d94-c7d1-4db5-ac41-b1ef295c70d3)
![image](https://github.com/PlanetTheCloud/project-logged/assets/35788716/13cda6b0-8fb9-4834-91ed-8deac3c1e84c)
![image](https://github.com/PlanetTheCloud/project-logged/assets/35788716/cef20414-a62a-4ee7-ae30-c9b48ad1eb53)
![image](https://github.com/PlanetTheCloud/project-logged/assets/35788716/6a0df4d7-e263-439a-a60d-f057f86f6bda)
![image](https://github.com/PlanetTheCloud/project-logged/assets/35788716/9d576883-c1c1-4826-a5b0-48a3d7c3d910)
![image](https://github.com/PlanetTheCloud/project-logged/assets/35788716/5f09b540-b10d-46cb-aa72-258c24e53788)
![image](https://github.com/PlanetTheCloud/project-logged/assets/35788716/0294aa77-38cf-4fb9-a2a1-08386aefced8)
