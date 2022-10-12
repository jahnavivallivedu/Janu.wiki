# Difference between @ and wait operator:
Generally both the @ and wait operators are used to waiting for an event to be triggered. The main difference  between  @ and wait is that when waiting of an event and triggering of an event takes place at same time then @ cannot detect the triggering where as wait can detect the triggering of  the event and then executes .Lets see the difference between @ and wait with a code below .  
**code  snippet:**  
~~~
module wait_example;
  event e;
  initial begin 
    $display($time,"\t triggering the event");
    ->e;
  end 
  initial begin
    $display($time,"\t waiting for the event using wait");
    wait(e.triggered);
    $display($time,"\t event is triggered using wait");
  end
  initial begin
    $display($time,"\t waiting for the event using @");
    @(e.triggered);
    $display($time,"\t event is triggered using @");
  end
endmodule
~~~
# wait_order():
wait_order() method is used to specify the events to be triggered in a particular order. It block the processes until all the events are  triggered in the specified order.  
**syntax:**  
**wait_order(event_1,event_2....event_n);**  
**Example:**  
~~~ 
event e1;  
event e1;     
event e2;  
event e3; 
wait_order(e1,e3,e2); 
~~~ 
In the above example the events will get triggered in the order e1 then e3 and then e2 ,then only process gets executed otherwise it block the process. If we have specified the order and events are not executed in the order we have given then run time error is generated. To avoid this error we can use else statement so we can get user message under else if events are not triggered in the order. Lets see with example  
**Example:**  
` wait_order(e1,e3,e2) `  
`else display("events are out of order"); `



In this example, if events are not triggered in the given order a user message in else statement is displayed, instead of run time error being generated.  
**code  snippet:**   







 


