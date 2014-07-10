## Installation

1. Download the ZIP from this repository and then unzip it into your sites plugins folder which is normally in `wp-content/plugins`. This should mean the plugin files end up in `wp-content/plugins/wpbroadbean`.
2. Activate the plugin from the Plugins menu in the WordPress admin.
3. You will now see a new WP Broadbean menu has been added to the bottom on the WordPress admin menu. Hover over this to reveal and then click on Settings.
4. The first step here is to choose a username and password to use for your Broadbean feed. This will be passed to Broadbean so that when they send a job to your site they are going to send this information as well as confirm that the it is Broadbean sending the information. Set this once and then leave it along!
5. You also need to select which page in your site is going to be used for applications. Choose the correct page from the drop down and then copy the short code below to add to that page.
6. Add the `[wpbb_applicationform]` short code to the page you have chosen for applications. Add this to the pages content editor and it will be replaced with an application form.

This should get you set up and ready. The next step is to submit your Broadbean feed initiation.

The plugin creates an end point for Broadbean to submit the jobs to. The end point is as follow:

`http://domain.com/?wpbb-broadbean`

Obviously replacing appropriately with your domain. This should be the address to give to Broadbean as to where they post their data to.