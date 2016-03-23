Jobs can be deleted from within Broadbean rather than having to login to WordPress to remove them. To do this Broadbean will send a delete command.

The sample XML below is how you would delete a job. The job with the given job reference is deleted.

```
<?xml version="1.0" encoding="UTF-8"?>
<job>
	
    <command>delete</command>
    <username>davisnolan</username>
    <password>b39Ksev2uGEuP8KL3BVyEhRNNC8WeBLGhj7EfYYMh7bv72ZhFp</password>
     
    <!--
	the reference of the job to delete 
	-->
    <job_reference>abc123</job_reference>
    
</job>
```