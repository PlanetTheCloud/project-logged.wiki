# Introduction

# Important Changes
* Terms of Service and Privacy Policy page have been moved from `/auth/read/<page>` to `/auth/<page>`.

# Installation & Requirements

# Setting Up

# Config
Configuration files are located under `sys-auth/config` and serve as the only file needed to be edited for normal installation. Below are the details for each config file.
## System 
* `development_mode`: bool  
Development Mode adds more context information to the response and could expose sensitive or critical information.
* `maintenance_mode`: bool  
Denies entry to the site without the correct key supplied.
* `maintenance_key`: bool  
The key to enter the site while under maintenance. Append the key to the GET parameter (ex. example.com?KEY_HERE).
* `lockdown_mode`: bool  
Disables all API access. Meant to be used during an attack. Logins will still work, but all state-changing operations are blocked.  
* `language`: string  
A 2-letter language identifier. See #translation.
* `use_https`: bool  
If enabled, the site will try to redirect to the https version.
* `cpanel_url`: string  
MOFH cPanel domain without the protocol or trailing slash.
* `domain_selection`: array  
List of your domains that have been connected to MOFH.
* `blacklisted_tld`: array  
List of Top Level Domains to blacklist.
* `default_plan`: string  
Your default plan name (you can find this in your Admin Panel).
* `features`: array  
Enables/disables specific optional features.

# Security 

# Error Codes
Here are the list of error codes that could be shown to the user:
* `HA010`: MOFH Configuration error  
This error occurs when MOFH is unable to create an account due to an incorrect cPanel url or incorrect domain extension (See #domain_selection).