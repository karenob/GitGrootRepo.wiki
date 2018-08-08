Welcome to the GitGrootRepo wiki!

Website Requirements:
       * Create new instance AWS
       * Create new instance Azure
       * For both, send out approval message via email to setup with link
		* Stretch goal would be text message with same link
	* Provide ability to delete AWS/Azure instance by approver, requestor

	1. Matt - lambda for Azure
	2. Robert - lambda for AWS
	3. Reid - step functions
	4. Karen & Jackie - HTML pages
		a. Login page
		b. Configuration page
		c. List of servers setup page

FLOW:
Initial page - (no login) request server
Request server page - specify details - dropdowns, AWS/Azure, etc.  Click Submit, then
* Email sent to requester 
* Email sent to approver

Requester email - include a "withdraw" link (optional)
Approver email - include 2 links:
1. Complete request 
1. Deny request

ARN - Amazon resource name
Step functions will be used

Reid to look into whether we can use HTTPS