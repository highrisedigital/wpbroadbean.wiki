Once you have the plugin setup following the instructions on setup, you are ready to submit your Job Board registration. This is where Broadbean build the feed to your site ready to send jobs. **Please note there is a fee for this, I think it is around £4000**.

Visit the following URL:

http://api.adcourier.com/docs/index.cgi?page=jobboards_register

Complete the forms on that page with the information below. Lets take each input required one at a time and explain what you need to enter.

**Job Board / Client website**

This is simply the name of the company that is having the feed setup. Most likely it is the name of the job board as it appears when you login to Broadbean.

**Posting URL (LIVE environment)**

This is the URL to which Broadbean should send the feed to. You should use `http://domain.com/?wpbb-broadbean` obviously replacing domain.com with your sites domain.

**Staging URL (TEST environment where available)**

This is not needed but it is a good idea if you have a staging site to pass the corresponding staging URL for where to post the data to. This allows you to get the feed working before the site is live.

**Test Credentials**

This is the username and password that you set on the WP Broadbean Settings screen in the WordPress admin.

**List of fields to be submitted**

These are all the fields or pieces of information that Broadbean will send to your site for each job that is sent. The spreadsheet below should be fine to send and work well with this plugin.

https://docs.google.com/spreadsheets/d/1Md4nMlSB6diMlTo49sru89UAqj4vqFzvFUObyMnphPY/edit?usp=sharing

**Pre-defined values**

Some of the fields that are sent will have values that have to be pre-defined. For example you may want to choose from a drop down list in the Broadbean interface rather than free text. You can use the spreadsheet below to upload here:

https://drive.google.com/file/d/0B2s4pFp2ee-6QS1oMDVHWlZleTg/edit?usp=sharing

The job category and job location sections you will need to add to in that spreadsheet. You should add these in WordPress in the WP Broadbean section of the admin. Once added there you should add them to the appropriate tabs on the spreadsheet. Make sure the "Value to be Submitted" is the name of your location/category in WordPress.

**Example of the expected XML**
You can use the example XML file below to upload here. Just save as and then upload in the form:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<job>
    <command>add</command>
    <username>username</username>
    <password>password</password>
    <contact_name>Bob Smith</contact_name>
    <contact_email>bob@smith.com</contact_email>
    <application_email>bob.12345.123@smith.aplitrak.com</application_email>
    <job_reference>ZZZZZZ</job_reference>
    <job_title>Another Test Engineer</job_title>
    <job_type>Contract</job_type>
    <job_duration>6 Months</job_duration>
    <job_startdate>ASAP</job_startdate>
    <job_description>This is the detailed description</job_description>
    <job_short_description>This is the short description</job_short_description>
    <job_location>London</job_location>
    <job_location_tags>Tag1, Tag 2</job_location_tags>
    <job_category>Marketing</job_category>
    <salary_currency>gbp</salary_currency>
    <salary>23000</salary>
    <salary_per>annum</salary_per>
    <featured_job>1</featured_job>
    <apply_with_linkedin>1</apply_with_linkedin>
</job>
```

**HTML Support**

These should be the HTML tags you want to disallow where you have indicated that HTML is supported for a field. Use the following, or can add an remove if you feel it needs it.

```html
<script>
<iframe>
<object>
<style>
```

**Aplitrak - Support**

Set this to yes.

**Which field should we submit our tracking address to?**

This should be tracked to the `application_email` field.

**Will we find the candidates email address in the ‘from’ field or the ‘reply to’ field?**

This will be in the from part of the email.

**Will you be supporting an Applyonline URL?**

Yes

**Success Message**

Set this to `Success!`

Finally add your developer contact details to the bottom so that Broadbean can contact you about the feed.