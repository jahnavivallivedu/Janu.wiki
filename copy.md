# object copy method():
UVM object has copy method to copy the content of one object to another object. This copy method is same as deep copy in systemverilog.  
**syntax:**  
`Destination.copy(source);`   
**code snippet:**  
```
`include "uvm_macros.svh"
 import uvm_pkg::*;  
class mem_seq_item extends uvm_sequence_item;
  rand bit [3:0] a;
  rand bit       b;
  rand bit       c;
  
  //Utility and Field macros,
  `uvm_object_utils_begin(mem_seq_item)
  `uvm_field_int(a,UVM_ALL_ON)
  `uvm_field_int(b,UVM_ALL_ON)
  `uvm_field_int(c,UVM_ALL_ON)
  `uvm_object_utils_end
  
  //Constructor
  function new(string name = "mem_seq_item");
    super.new(name);
  endfunction
  

endclass

//-------------------------------------------------------------------------
//Simple TestBench to access sequence item
//-------------------------------------------------------------------------
module seq_item_tb;
  
  //instance
  mem_seq_item seq_item_0;
  mem_seq_item seq_item_1;
  
  initial begin
    //create method
    seq_item_0 = mem_seq_item::type_id::create("seq_item_0"); 
    seq_item_1 = mem_seq_item::type_id::create("seq_item_1");
    
    seq_item_0.randomize(); //randomizing the seq_item   
    seq_item_0.print();     //printing the seq_item_0
    
    //copy method
    seq_item_1.copy(seq_item_0); //copy seq_item_0 to seq_item_1
    seq_item_1.print();          //printing the seq_item_1
    
  end  
endmodule  
```  
**code output**:  

 <img width="598" alt="copy _uvm" src="https://user-images.githubusercontent.com/113413253/198210622-1bf24bf6-3827-4121-bd27-f0e7a3e1d3ce.png">    

 
   
By using the method "seq_item_1.copy(seq_item_0); " the contents of seq_item_0 are copied in to seq_item_1.  
# object clone method():  
object clone method is same as object copy but the only difference is that clone method create an object and returns the copy of the object so, that clone method saves the time of creating another object before copying. simply we can say that clone method is create method followed by copy method .In clone method $cast is used because we are assigning a parent class handle to a derived class handle.  
**syntax**  
`$cast(destination,source.clone());`  
**code :**  
```   
`include "uvm_macros.svh"
 import uvm_pkg::*; 
class mem_seq_item extends uvm_sequence_item;
  rand bit [3:0] a;
  rand bit       b;
  rand bit       c;
  
  //Utility and Field macros,
  `uvm_object_utils_begin(mem_seq_item)
  `uvm_field_int(a,UVM_ALL_ON)
  `uvm_field_int(b,UVM_ALL_ON)
  `uvm_field_int(c,UVM_ALL_ON)
  `uvm_object_utils_end
  
  //Constructor
  function new(string name = "mem_seq_item");
    super.new(name);
  endfunction
  

endclass

//-------------------------------------------------------------------------
//Simple TestBench to access sequence item
//-------------------------------------------------------------------------
module seq_item_tb;
  
  //instance
  mem_seq_item seq_item_0;
  mem_seq_item seq_item_1;
  
  initial begin
    //creating seq_item_0  
    seq_item_0 = mem_seq_item::type_id::create("seq_item_0"); 
    
    seq_item_0.randomize(); //randomizing the seq_item   
    seq_item_0.print();     //printing the seq_item_0
    //clone method
    $cast(seq_item_1,seq_item_0.clone()); cloning seq_item_0 to seq_item_1
    
    seq_item_1.print();          //printing the seq_item_1
    
  end  
endmodule   
```    
In the code we created object  seq_item_0  but object seq_item_1 is not created ,even though the clone method creates the object seq_item_1 and copies the content of seq_item_0 to seq_item_1  

**code output:**  

   <img width="598" alt="copy _uvm" src="https://user-images.githubusercontent.com/113413253/198214527-7a90bee0-31e2-4e89-94b1-88bc24f50461.png">   

In the output we an see that by using "$cast(seq_item_1,seq_item_0.clone());" the clone method creates the object seq_item_1 and copies the content of seq_item_0 to seq_item_1.
   






