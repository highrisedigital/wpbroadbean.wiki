Broadbean will require you to provide them with a sample XML file which they can use to build the feed from Broadbean to WordPress. This is essentially how they will send the data to your WordPress website. This is also the same format used for editing a job. WordPress uses the Job Reference in order to find a job with the same reference. If it finds a job with the reference of the job sent, it updates that job rather than creating a new one.

Below is a sample XML file for adding a job.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<job>
	
	<!--
	This is either an "add" or "delete" command
	-->
    <command>add</command>
    <username>username</username><!-- you add this in the plugin settings page -->
    <password>password</password><!-- you add this in the plugin settings page -->
    
    <job_title><![CDATA[WordPress Developer]]></job_title>
    
    <!--
	The description of the job - standard html writing tags are allowed
	but no script or style tags should be allowed.    
	-->
    <job_description><![CDATA[This is the description of the job which can contain some <strong>HTML</strong> such as:<ul><li>A list item</li><li>Another list item</li></ul>]]></job_description>
    <short_description>The job short description. This is the post excerpt.</short_description>
    
    <!--
	All of these nodes for job type, location, industry and skills
	should be sent as a comma seperated list of values
	e.g. for Location it could be Dublin, Cork 
	Job industry, type and location should be chosen from a pre-defined list
	therefore a select input would work well.
	Job skills can be a free text input, making sure skills are seperated with a comma
	-->
    <job_type>Permanent</job_type><!-- one of either Contract or Permanent -->
    <job_location>London</job_location><!-- standard Broadbean location list -->
   	<job_industry>IT</job_industry>
	
	<!--
	Commas seperated list of appropraite skills - free text - optional
	-->
    <job_skills>PHP, HTML, Javascript</job_skills>
    
    <!--
	Job Start date can be a free text input. Therefore the user
	could adda date or string based date. All these would be fine:
	01-12-2015 or 1st December 2015 or ASAP
	-->
    <job_startdate>ASAP</job_startdate>
    
    <!--
	This is the aplitrak email address where applicants applications are
	sent to so they are tracked in Adcourier. 
	-->
    <application_email>bob.12345.123@smith.aplitrak.com</application_email>
    
    <!--
	Just a standard text input for the jobs reference 
	-->
    <job_reference>abc123</job_reference>
    
    <!--
	Salary to and salary from are integers
	-->
    <salary_from>25000</salary_from>
    <salary_to>30000</salary_to>
    
    <!--
	This should be a select choice of either
	day, week, month or annum (sent lowercase)
	-->
    <salary_per>annum</salary_per>
    
    <!--
	This should be a select choice of either
	GBP or EUR (sent uppercase)
	-->
    <salary_currency>GBP</salary_currency>
    
    <!--
	Salary should be a standard text field to
	add salart information along with benefits etc.
	-->
	<salary>Up to €30,000 plus hardware allowance.</salary>

	<!-- all optional -->
    <contact_email>contact@domain.com</contact_email>
	<contact_tel>01234 567 890</contact_tel>
	<contact_name>John Smith</contact_name>
	<contact_url>http://compnay.com/contact/</contact_url>
	
	<!-- interger number of days -->
	<days_to_advertise>28</days_to_advertise>

	<!-- free text string no html or character limit -->
	<job_duration>6 months</job_duration>

	<!-- valid date in the format DD/MM/YYYY -->
	<job_start_date>01/01/2016</job_start_date>
    
</job>
```