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
In  the above code events e1,e2,e3 are declared, using wait_order we are specifying the events to be triggered in the order e1,e3,e2.so only if events are trigerred in the given order e1->,e3->,e2 then only the statement below wait_order executes otherwise else statement will execute.  
**code output:**   
<img width="1495" alt="wo 1" src="https://user-images.githubusercontent.com/113413253/195480355-a23a3202-e024-4be1-b5cd-4dbde4aad5c8.png">    
As we are using questa simulator in terminal so it does not supports wait_order so we are getting syntax error.so EDA playground is used with synopsis tool to get output. Lets see the EDA output below  
<img width="478" alt="wo eda" src="https://user-images.githubusercontent.com/113413253/195482035-3948abde-96ec-4217-992a-a0cdae42fc5a.png">  
In the output as e1 is at 2ns so it gets triggered first then e3 is at 6ns so next e3 is triggered similarly e2 is triggered at 8ns .so all the events are triggered in the given order e1->e3->e2.so the statement below the wait_order "events triggered in-order " gets executed otherwise else statement "events triggered out-of-order" gets executed.  
# Merging events
In merging events one event variable is assigned to another variable then another event variable is also triggered at same time when first event is triggered due to merging. It means when second event variable is assigned to first event variable then second event variable waits and block the processes until the first event variable is triggered.  
**syntax:**  
`event variable 1=event variable 2;`
**Example:**   
event a;
event b;
event b=a; // Merging events a and b  
** code snippet :**   
``` 
module merge_events;
  event a,b;
  initial begin
    fork
    #50 ->a; 
    #30 ->b;
    #20 b = a;
      begin 
        wait(a.triggered);
        $display("[%0t] event a is done",$time);
       end    
         begin 
           wait(b.triggered);
           $display("[%0t] event b is done ",$time);
         end
    join
  end
endmodule  
```   
In the above code events a,b are declared then a,b events are merged by b=a.  
**code output:**  
<img width="252" alt="merge e" src="https://user-images.githubusercontent.com/113413253/195529401-4e2da087-b741-4014-ab9f-4ce1bed3e227.png">  
Merging events is not supported by questa simulator so it is executed in EDA that too only using cadence tool to get output. Actually event b should trigger at 30ns and event a should trigger at 50ns but we merged event a to event b so event a is also triggered at 30 ns instead of 50 ns. So both the events a,b are triggered at same time i.e at 30ns  
# Blocking and Nonblocking events:  
## Blocking event
Generally blocking events are triggered using -> operator. Blocking events work in active region so when waiting of an event and triggering of an event takes place at same time then @ operator block the process still event is triggered so in this way -> operator block the events when waiting of an event and triggering of an event takes place at same time .But we can use wait operator to avoid this blocking.  
**syntax:**  
`-> event name`  
**Example:** 
event BJT;
-> BJT; // event triggered using blocking triggering//  
**code snippet:**  
```  
module blocking_event;
  event BJT;
  initial begin 
    $display($time,"\t triggering the event");
    ->BJT;
  end 
  initial begin
    $display($time,"\t waiting for the event using wait");
    wait(BJT.triggered);
    $display($time,"\t event BJT is triggered using wait");
  end
  initial begin
    $display($time,"\t waiting for the event using @");
    @(BJT.triggered);
    $display($time,"\t event BJT is triggered using @");
  end
endmodule  
```   
**code output:**  
  

<img width="493" alt="block e" src="https://user-images.githubusercontent.com/113413253/195558903-33c7d17d-3c71-454e-9186-3142aee2c600.png">  
As event BJT is declared using blocking triggering -> BJT.AS blocking triggering and @ both work in active region so when triggering and waiting of an event takes place at same time at 0ns by using @ operator it block the statement "event BJT is triggered using  @", below @(BJT.triggered)But we can use  wait(BJT.triggered) to detect the triggering so it displays the statement "event BJT is triggered using @".
  
## Non blocking event  
    


Non blocking event is triggered using ->> operator. As non blocking event triggering works in non blocking region and wait or @ works in active region so even though when waiting of an event and triggering of an event takes place at same time so @ does not blocks the process so --> is called as non blocking triggering. This is the difference between blocking and non blocking events.  

**syntax:**  
 `->>event name`  
 
**Example:**  
event BJT;
->> BJT; // event triggered using non blocking triggering//   
**code snippet**  
```  
module non_blocking;
  event BJT;
  initial begin 
    $display($time,"\t triggering the event");
    ->>BJT;
  end 
  initial begin
    $display($time,"\t waiting for the event using wait");
    wait(BJT.triggered);
    $display($time,"\t event BJT is triggered using wait");
  end
  initial begin
    $display($time,"\t waiting for the event using @");
    @(BJT.triggered);
    $display($time,"\t event BJT is triggered using @");
  end
endmodule  
```  
In the above code event BJT is declared using non blocking triggering ->>BJT so even though when waiting of an event and triggering of an event takes place at same time so @ does not blocks the process as non blocking triggering works in non blocking region where @ works in active region so @ unblock the process below the  @(BJT.triggered);  
**code ouput:**  
<img width="477" alt="non block e" src="https://user-images.githubusercontent.com/113413253/195565988-dff46412-3239-438b-a662-24d4f30aa056.png">   
As in the code BJT is declared using non blocking triggering ->>BJT so even though both waiting of an event and triggering of an event takes place at same time then @ does not  block the process so statement " event BJT is triggered using @" below @(BJT.triggered); whereas in case of blocking event it block the process so statement " event BJT is triggered using @" is not displayed .This is the main difference between blocking and non blocking event triggering.


















 


