The plugin ships with jobs having the default fields (meta data) which Broadbean use on their default feed. A list of the  default fields is below for reference (their meta key is in the brackets):

* Salary (`_wpbb_job_salary`) - a text field for adding salary information e.g. £25000 / year plus added benefits
* Salary benefits (`_wpbb_job_salary_benefits `) - test field to describe any benefits offered
* Salary per (`_wpbb_job_salary_per`) - a choice of either per hour, week, month, annum
* Salary from (`_wpbb_job_salary_from`) - number of lower end of salary range for this job
* Salary to (`_wpbb_job_salary_to`) - number of upper end of salary range for this job
* Contact email address (`_wpbb_job_contact_email`) - this can be used to provide a contact email address for a person or consultant associated with the job
* Contact Tel (`_wpbb_job_contact_tel`) - as above but for a contact telephone number
* Contact URL (`_wpbb_job_contact_url`) - as above for this time a specific URL or link for a person
* Contact Name (`_wpbb_job_contact_name` ) - as above for the name of the person sending this job
* Application tracking email (`_wpbb_job_broadbean_application_email`) - this is the email address, unique to each job used for tracking applications (sent from Broadbean and auto-generated for you)
* Job reference (`_wpbb_job_reference `) - a unique reference for the job
* Days to advertise (`_wpbb_job_days_to_advertise`) - number of days your job should be advertised for. After this number of days the job is removed/hidden from the site
* Job duration (`_wpbb_job_duration`) - text field outlining the duration of the post
* Job start date (`_wpbb_job_start_date`) - date the jobs starts

The plugins is heavily extensible and thus this allows you to add and remove fields that you don't want to use.

## Adding a Job Field

The plugin adds all fields using a filter named `wpbb_job_fields `. If you want to add a field to post additional data about a job you need to run a function that adds an array to the existing fields array using this filter. An example is provided below:

```php
<?php
function wpbb_add_new_field( $fields ) {
	
	/* add our new field to the array of existing fields */
	$fields[ 'job_role' ] = array(

		// label shown in the WordPres admin
		'name'		=> 'Job Role',

		// this is the meta key - best prefixed with _wpbb_ to be consistent
		'id'		=> '_wpbb_job_role',

		// this is the XML field for this job field which broadbean will send the value in
		'bb_field'	=> 'job_role',

		// description to show in the admin near the label and input
		'desc'		=> 'Outline the may role of this job.',

		// the type of input this show be in the admin e.g. text, select, textarea
		'type'		=> 'textarea',

		// whether you can edit the field in the post edit screen - true means you can't
		'readonly'	=> false,

		// layout columns on a 12 column grid
		'cols'		=> 12,

		// show or hide the field from being outputted on the job permalink template
		'show_on_fronted' => false
	)

	/* return the modified fields array */
	return $fields;

}

add_filter( 'wpbb_job_fields', 'wpbb_add_new_field' );
```

## Removing a Job Field

Fields can be removed using the same `wpb_job_fields` filter and unsetting them from the fields array. Below is an example of how to remove the days to advertise field.

```php
<?php
function wpbb_remove_field( $fields ) {
	
	// unset with the array key
	unset( $fields[ 'days_to_advertise' ] );

	/* return the modified fields array */
	return $fields;

}

add_filter( 'wpbb_job_fields', 'wpbb_add_new_field' );
?>
```