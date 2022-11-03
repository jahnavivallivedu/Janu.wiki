## End of elaboration phase :  
Basically phases are used for synchronization between testbench components. These phases are nothing but predefined functions and tasks provided in uvm_component. Each component will goes through these predefined phases and it proceed to next phase only when current phase gets executed.      
                        End of elaboration phase is a function which executes at 0 simulation time. It comes under BUILD phase.In the predefined order this phase comes before start of simulation phase and comes after connect phase. End of elaboration phase executes in bottom to top methodology. In End of elaboration phase verification environment has ben assembled                
### Functions of End of elaboration phase:  
1. It displays uvm topology it means structure of the design which is hierarchical information.  
2. It is used to make final time adjustments and changes to structure, configuration in testbench architecture before simulation.  
3. It  opens the files and define additional configuration settings
4. It is used to display startup simulation messages.  
**Class Hierarchy**:   
The complete phasing mechanism is subdivided into 3 phases: uvm_topdown_phase, uvm_bottomup_phase and uvm_task_phase.  
uvm_void   
uvm_object  
uvm_phase  
uvm_bottom_up phase    
**Class Declaration**:   
`class uvm_end_of_elaboration_phase extends uvm_bottomup_phase`
  












