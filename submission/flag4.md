Flag 4 – Non-Linear Control Transfer Abuse

Invariant  
The program should follow a normal step-by-step execution flow while
handling requests.

Telemetry  
I added logging at different stages like request start, policy execution,
and response sending to track the execution order.

Observation  
Not Observed.

All stages were executed in the correct order without skipping any step.

Security Impact  
If execution jumps between steps, an attacker could skip authorization
checks without being noticed.

Limitations  
This method may not detect attacks that still follow the expected order
but change internal behavior.
