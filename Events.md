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
In the code triggering and waiting of an event takes place at same time at 0ns.wait will trigger the event whereas "@" cannot detect the triggering  
**code output:**   
<img width="814" alt="wait sc 1 b2" src="https://user-images.githubusercontent.com/113413253/195279389-26f997ba-0082-47ef-8540-f1545eec51c3.png">  
In the output we can see that triggering and waiting of an event takes place at same time at 0ns then wait can detect the triggering so it displays the statement 'event is triggered using wait "where as @ cannot detect the triggering so the display statement below @ is not executed.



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
~~~
module wait_order;
  event e1; //declaring event e1
  event e2; //declaring event e2
  event e3; //declaring event e3
  
  initial begin
    fork
      //process-1, triggers the event e1
      begin
        #6;
        $display($time,"\tTriggering The Event e3");
        ->e3;
      end
      //process-2, triggers the event e2
      begin
        #2;
        $display($time,"\tTriggering The Event e1");
        ->e1;
      end
      //process-3, triggers the event e3
      begin
        #8;
        $display($time,"\tTriggering The Event e2");
        ->e2;
      end
      //process-4, wait for the events to trigger in order of e1,e3 and e2
      begin
        $display($time,"\tWaiting for the Event's to trigger");
        wait_order(e1,e3,e2)
          $display($time,"\tEvent's triggered Inorder");
        else
          $display($time,"\tEvent's triggered Out-Of-Order");
      end
    join
  end
endmodule  
~~~ 







 


