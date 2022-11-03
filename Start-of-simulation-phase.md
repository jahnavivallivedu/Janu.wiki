## Start of simulation phase :  
Start of simulation phase is also a function in which simulation takes place at 0ns.This phase comes before actual simulation that is before RUN phase. Start of simulation phase is also a bottom to top methodology. Both End of elaboration and Start of simulation phase executes in bottom to top methodology because for printing topology, adjusting of the environment, accessing configuration information and this can only be possible in hierarchical fashion in bottom up only after build phase finish its execution. It belongs to run time phase so run phase will get executed from start of simulation phase .Generally both  End of elaboration and Start of simulation phase are used for displaying uvm hierarchy information.  
###**Functions in Start of simulation phase:**    
1.It displays environment topology this is also done in  End of elaboration phase but any changes and additional modification settings are displayed in start of simulation phase.  
2.set debugger breakpoint  
3.set initial run time configuration values.  
4.In this phase simulation engines ,debuggers, runtime tools have started and synced  
5.verification  environment is configured and ready to be started  
**Class Hierarchy**:   
The complete phasing mechanism is subdivided into 3 phases: uvm_topdown_phase, uvm_bottomup_phase and uvm_task_phase.  
uvm_void   
uvm_object  
uvm_phase  
uvm_bottom_up phase    
**Class Declaration**:   
`class uvm_start_of_simulation_phase extends uvm_bottomup_phase`


   