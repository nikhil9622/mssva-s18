Flag 5 – Unobserved Execution Path Activation

Invariant  
All important parts of the authorization process should be visible
through logging.

Telemetry  
I added logs to all important execution points to ensure no part runs
without being recorded.

Observation  
Not Observed.

Every request produced all expected log messages during execution.

Security Impact  
If some execution paths are hidden, attackers could change behavior
without detection.

Limitations  
If logging is bypassed or removed, this method may not detect the attack.
