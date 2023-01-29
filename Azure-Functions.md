Create a "serverless" event-driven experience that extends the existing Azure App Service platform by building "nanoservices" that can scale based on demand.

"Serverless" - literally not meant without a server, but more on does not have dedicated server
"Serverless Computing" - design consumption model, pay per use

### Common Scenarios
Time-based processing


### Type
* BlobTrigger
* EventHubTrigger
* Generic webhook
* GitHUb webhook
* HTTPTrigger
* QueueTrigger
* ServiceBusQueueTrigger
* ServiceBusTopicTrigger
* TimeTrigger
* Blank & Experimental

### Security Basics
Authentication - verify the identity of a user or resource
Authorization - determines the user access rights, what you're allow to do

Azure Function - Authorization Levels
Anonymous - public
Function - default. Function specific API key is required
System - They can access all the functions within the host
Admin
User

Different ways of pretecting Azure Functions
* Identity Provider - AzureAD, Google, Microsoft, Gmail, Facebook
* API Management
* Network/IP Restrictrions
* Managed Identities - service principal
* Client certificates 
* Defender for Cloud
* Log Analytics



























