Jobs can be deleted from within Broadbean rather than having to login to WordPress to remove them. To do this Broadbean will send a delete command.

The sample XML below is how you would delete a job. The job with the given job reference is deleted.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<job>
	
    <command>delete</command>
    <username>username</username>
    <password>password</password>
     
    <!--
	the reference of the job to delete 
	-->
    <job_reference>abc123</job_reference>
    
</job>
```