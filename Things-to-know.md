# Things to know
A collection of notes around sending emails that may be helpful to others using the Obelisk Email integration.

### Azure Communication Services
#### Rate limits
Be careful with this, especially if you have some kind of background job or batch process to send lots of emails over a short time frame.
By default, Azure Communication Services (ACS) has a limit of 100 per hour, unless you explicitly request a higher limit
https://learn.microsoft.com/en-us/azure/communication-services/concepts/service-limits#rate-limits

This may manifest itself in a couple of ways:
* Slow performance to send emails once the limit has been reached (around 30 seconds or so)
* HTTP 429 in Application Insights -> Dependencies (if your application is deployed to Azure)

If you need to request a higher limit, an Azure Support Ticket can be created as described here:
https://learn.microsoft.com/en-us/azure/azure-portal/supportability/how-to-create-azure-support-request
1. Go to Azure Portal -> subscription where the application lives
2. Select Help + Support
3. Click Create new support request
4. In the problem description, choose Issue Type as 'Technical', select your ACS resource and add a brief summary.

To send the ticket, the request must be in the following format:
```
Customer Information 
Company name: <Company Name>
Company website: <Company Website>
Please provide a brief description of your business: Some description about what your business does

Email Service Information 
Subscription ID: <Azure Subscription ID>
Azure Communication Services Resource Name: <ACS resource name>
Is your custom domain already set up and currently used for sending messages:  <Yes if you are using a custom domain, rather than a managed domain>
Indicate the domain from which you are currently sending emails:  <Configured email domain>

Usage Information
1. What type of emails do you send?
2. Please specify the expected volume of emails you plan to send:  
	- What is the maximum rate of messages per minute that you require?

Additional Information 
Question: What is the source of the email addresses that you use for sending your messages?
Note: The source of the email addresses that you send your messages to plays a crucial role in the effectiveness and compliance of your email marketing campaigns. Providing details about the source of your email addresses helps us understand how you acquire and maintain your subscriber list.

Question: How do you currently manage and remove email addresses that have unsubscribed or resulted in bounce backs from your mailing list? 
Please explain if you have an automated process in place that handles unsubscribes when recipients click on the 'unsubscribe' link in your emails. Additionally, if you receive bounce/undeliverable notifications, can you include how you handle those and whether you have any mechanism to automatically remove email addresses that result in consistent bounces. 

```

Also please keep in mind that the person initiating the support request must have Owner/Contributor permission on the subscription and you'll also need to have the Standard Microsoft support option in order to do this. Possibly the 'Developer' tier can as well, so your mileage may vary - but that is meant to be limited to non-production environments/non-professional workloads.