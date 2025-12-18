Flag 2 – Return Address Integrity Violation

Invariant  
After a policy function finishes execution, the program should return to
the correct place in the code.

Telemetry  
I added logging when the policy function starts and when it ends.
This helps to check whether the function returns normally.

Observation  
Not Observed.

For every policy function call, the function returned correctly and the
program continued as expected.

Security Impact  
If the return address is changed, an attacker could change the program
flow and skip important security checks.

Limitations  
This method may not detect attacks that happen outside the logged
functions.
