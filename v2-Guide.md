# Introduction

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

