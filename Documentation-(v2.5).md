# Introduction
Welcome to the official documentation for Project LOGGED! LOGGED provides a straightforward solution for implementing secure login and signup (authentication) systems on your MOFH (My Own Free Host) website. Designed for ease of installation and minimal maintenance.

# Version 2.5 Updates
Version 2.5 brings several enhancements and corrections, as well as a significant overhaul to the multi-site system. However, it's important to note that with this update, some features from version 2.1 have been deprecated. These include the custom domain feature and the easier multi-site system introduced in v2.1. Instead, we're reverting to the multi-site system used in version 1.8 (with improvements of course).

# Key Features
* Simple setup-and-forget implementation
* Secure login and signup functionalities
* Compatibility with MOFH-hosted websites
* Robust security measures
* Low maintenance requirements
* Enhanced multi-site system (reverting to v1.8 approach)
* Deprecated features: Custom domain support, easier multi-site system (introduced in v2.1)

# Important Changes
Here are the key changes that may affect interactions with Project LOGGED:
* *Stub Mode*: With stub mode enabled, pages will only render if they are whitelisted. Because LOGGED itself doesn't rely on persistent data, this approach should work in most cases. If you have custom implementations, please create an Issue on GitHub for assistance.  

# Requirements
* PHP 8.0+ (PHP 8.2 recommended)  
* Apache or NGINX with .htaccess parser (MOFH host have this by default)  
For NGINX, see NGINX section.