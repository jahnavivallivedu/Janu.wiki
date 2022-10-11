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