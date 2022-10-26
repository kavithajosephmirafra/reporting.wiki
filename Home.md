# setting of severity 

 To modify simulators default action,UVM allows to bind a Reporting Severity with a particular valid Simulator Action.  
 Usually it’s done inside the `start_of_simulation()` phase.

Actions can be assigned using` set_report_*_action()` functions.  
 These can be done for one or all in the priority order from lowest to highest.

 *set_report_severity_action(Severity, Action);  [Lowest Priority]  

 *set_report_id_action(ID, Action);

 *set_report_severity_id_action(Severity, ID, Action);  [Highest Priority] 


