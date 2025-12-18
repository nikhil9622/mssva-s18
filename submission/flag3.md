Flag 3 – Runtime Function Resolution Tampering

Invariant  
The policy function chosen by the program should not change before it is
executed.

Telemetry  
I logged the policy function address when it was selected and when it was
executed to make sure both are the same.

Observation  
Not Observed.

In all cases, the selected policy function and the executed function
matched.

Security Impact  
If the function pointer is changed at runtime, an attacker could force
the program to run a wrong policy function.

Limitations  
This method does not detect changes inside the policy function itself.
