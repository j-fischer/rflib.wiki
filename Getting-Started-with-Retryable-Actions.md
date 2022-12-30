## What are Retryable Actions

Retryable Actions is a concept of building asynchronous, custom actions that have a chance of failing in their execution, but are crucial to the operations of the org and should therefore be re-executed. A common example for such a use case is a web service based integration where a callout is made from Salesforce to a 3rd party system, i.e. Order Management System. 

Best practices for retries are that they should be time delayed with an increase interval between attempts. This is really hard to do on the Salesforce platform because of the transactional nature of requests. 

## How to Use Retryable Actions

Retryable Actions have multiple stages during their execution:
1. Identification of an Action event
2. Action Execution
3. Action Re-Execution (up to 8 times if required)

