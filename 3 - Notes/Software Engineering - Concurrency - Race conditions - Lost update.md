Tags: [[__Software_Engineering]]
#SoftwareEngineering 

# Introduction
Two clients read the same data and update it independently. One update overwrites the other, so the other update is lost.

Example: Two users edit the same task / document.

Solutions:
- Optimistic concurrency control (version numbers) ([[Software Engineering - Concurrency patterns - Optimistic Concurrency Control (OCC)|link]]).
- Pessimistic locking (lock the record while modifying it).
## Withdrawing money twice from the same bank account
If we have in a bank account $100, and two processes want to withdraw money at the same time:
- Thread A: withdraw $80
- Thread B: withdraw $50

both processes might independently:
- check whether there is enough money to withdraw
- calculate how much money in the account will left

If both processes do it independently, without knowing that another process is also trying to withdraw money, we might end up in a situation where:
- Thread A:
	- checks 80 < 100 - can withdraw money
	- calculates how much money will left: 100 - 80 = 20
- Thread B:
	- checks 50 < 100 - can withdraw money
	- calculates how much money will left: 100 - 50 = 50

If the Thread B finishes and saves data last, we will end up with a total balance $50 and with $130 withdrawn.