WP Broadbean is a WordPress plugin which integrates [Broadbean job posting and distrbution](https://www.broadbean.com/uk/products/features/job-posting-distribution/) with a WordPress website.

Put simply, jobs you post and manage through Broadbean can be posted to your WordPress site as well as other job boards, meaning you only post them once. If you are a recruitment agency, company or individual using Broadbean, then taking advantage of this plugin could save you a lot of time and make managing jobs and applications much simpler.

> This Wiki provides documentation for version 3.0 of the plugin only.

## What Does this Plugin do?

The plugin provides a posting URL which Broadbean can post jobs to. The WP Broadbean plugin processes each job, creating job posts to display on your own WordPress site.

It creates the following:

* A Jobs custom post type
* Custom taxonomies for job type, job location, job industry and skills
* Associated job meta data including job reference and salary information

The plugin also integrates candidates applying for jobs on your WordPress site. This is done by an embedded application form and entries are all tracked through the Broadbean Aplitrak system. This means any candidate applications on your WordPress site will show up in Broadbean's tracking software along with applications from other sources.

## What do I need to do to get this working?

As this is a plugin that works with a third-party (Broadbean) it is not a plugin that you can activate and then it just works. Broadbean need to build an interface to allow you to send jobs to your WordPress site. The plugin then takes these jobs and creates job posts.

Therefore to get you started you need to tell Broadbean your sites posting URL and the format that the data should be in order for the posting to be successful. This information is provided in this Wiki - see the links on the right. Broadbean will expect at the very least the following:

* Posting URL
* Username
* Password
* [Sample Add XML](https://github.com/highrisedigital/wpbroadbean/wiki/Sample-XML---Adding-a-Job)
* [Sample Delete XML](https://github.com/highrisedigital/wpbroadbean/wiki/Sample-XML---Deleting-a-Job)

Should you require some assistance with this, [Highrise Digital](https://highrise.digital/broadbean-wordpress-integrations/) can provide a fully managed integration for you. For this we handle communication with the Broadbean integrations team and will get you up and running quickly providing them will all the information they need, getting the plugin installed and setup as well as testing everything once the integration is built.

## What does this plugin not do?

The plugin only really provides the endpoint for Broadbean to send the jobs too. It does not turn your WordPress website into a job board. It does not integrate a granular job search or handle anything such as auto job expiration or job alerts. It is meant to be a framework for you to develop your sites integration with Broadbean.

If you are looking for more details customisations and add-ons for the plugin then do please [get in touch](https://highrise.digital/contact/) and we can provide a quote for additional functionality.