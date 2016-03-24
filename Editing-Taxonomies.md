The plugin ships with 4 registered taxonomies for jobs. Taxonomies allow the jobs to grouped. The default taxonomies are (taxonomy name in brackets):

* Job Type (`wpb_job_type`) - usually used to set a job as Permanent, Temporary or Contract etc.
* Job Location (`wpb_job_location`) - used depending on your needs. Often with terms such as London, South East, North West
* Job Industry (`wpb_job_industry`) - some refer to these as sectors, but commonly to categories a job such as IT, Accounting
* Job Skills (`wpb_job_skill`) - unlike the others a non-hierarchical taxonomy for adding keywords to jobs

## Add a Taxonomy
Often you may want add your own taxonomy for jobs. A common request is adding a taxonomy for salary bands, instead of using the salary meta.

Of course adding a taxonomy can be done using the WordPress function `register_custom_taxonomy` however doing it this way will not register the taxonomy with the plugin. This would mean that data could not be sent from Broadbean in the XML file.

To add a job you must use the filter provided called `wpb_registered_taxonomies`. This contains an array of the taxonomies to include and therefore you add your own array into it for the taxonomy you want to register. Below is an example of adding a taxonomy for salary:

```php
function wpbb_wpbb_register_salary_taxonomy( $taxonomies ) {

	$taxonomies[ 'job_salary' ] = array(
		'taxonomy_name'		=> 'wpbb_job_salary',
		'bb_field'		=> 'job_salary', // this is the XML field to send data for this taxonomy
		'plural'		=> 'Job Salaries',
		'singular'		=> 'Job Salary',
		'slug'			=> 'job-salary',
		'menu_label'		=> 'Salary',
		'hierarchical'		=> true,
		'show_admin_column'     => true,
		'show_on_frontend'	=> true
	);

	return $taxonomies;

}

add_filter( 'wpbb_registered_taxonomies', 'wpbb_wpbb_register_salary_taxonomy' );
```

Registering the taxonomy this way will ensure that it is registered with WordPress as well as registered its XML field (`bb_field`) to send the data from Broadbean