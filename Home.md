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

Example:  

    `include "uvm_macros.svh"  
     import uvm_pkg::*;  
     class driver extends uvm_driver;  
    `uvm_component_utils(driver)  
     function new(string name="",uvm_component parent);
     super.new(name, parent);
     endfunction
  
    task run_phase(uvm_phase phase);
    super.run_phase(phase);
    `uvm_warning("TEST", "warning occured");
    `uvm_info("TEST","information severity--1 (info_none)", UVM_NONE);
    `uvm_info("TEST","information severity--2 (info_medium)", UVM_MEDIUM);
    `uvm_info("TEST","information severity--3 (info_low)", UVM_LOW);
    `uvm_error("TEST", "Error 1"); 
    `uvm_error("TEST", "Error 2");
    `uvm_fatal("FATAL", "A fatal error has occurred") 
    endtask 
    endclass

    module top;
    driver dri;
    initial begin
    dri=driver::type_id::create("dri",null);
    
    dri.set_report_severity_override(UVM_ERROR,UVM_WARNING);    
    dri.set_report_severity_id_override(UVM_FATAL,"FATAL",UVM_ERROR);
    run_test();
    end
    endmodule  

output:  
![image](https://user-images.githubusercontent.com/113428061/198188652-31c67f4a-5f61-44c9-a976-5dc4f8ff47ce.png)



  

