 ## Code Severity Control  
  
There are two methods listed here and the order of precedence from low to high   
we have a set of report severity override, which changes all reports of a given current severity to be new severity.  

We can also change a severity, by a combination of current severity and report ID using set report severity ID, override to change those reports to a new severity.  
Now these method calls are not hierarchically only affect a single component to which they are compiled.  
 
Also these methods can be called using a hierarchical path name so again call these inside of a test class,  
it gives you the ability to turn them on and off by switching between tests  

In order of percedence(low to high)  

* change a severity  
`set_report_severity_override(current_severity,new_severity)  `  

* change by severity ID pair  
`set_report_severity_id_override(current_severity, id, new_severity)`  

