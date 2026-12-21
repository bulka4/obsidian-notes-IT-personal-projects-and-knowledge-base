Tags: [[__Backend_Engineering]]
#BackendEngineering 

# Introduction
Data Consistency Patterns (also called distributed transactions) are patterns that maintain consistency across distributed services without a single database transaction.

They make sure that we don't end up in a situation where some services completed their task (updated data) while others failed.

Those patterns include:
1. Saga pattern - [[Backend Engineering - Data Consistency Patterns - Saga|link]] 
2. 2PC - [[Backend Engineering - Data Consistency Patterns - 2PC|link]] 
3. TCC - [[Backend Engineering - Data Consistency Patterns - TCC|link]] 
4. For event-driven systems:
	1. Outbox pattern - [[Backend Engineering - Data Consistency Patterns - Outbox pattern|link]] 