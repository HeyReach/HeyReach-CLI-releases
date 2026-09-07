# HeyReach CLI documentation

### Authentication

`heyreach auth check`

Use this command to check for the validity of a provided API key.

### Campaigns

Campaigns are a HeyReach resource that encompasses list of leads (contacts/people), exclusion criteria (to exclude specific leads from the list based on some condition), senders (LinkedIn accounts, that are used to execute actions upon the leads, cam be one or more), a schedule (providing start and end times as well as active days on which the campaign is active in), a start/end date (that starts and stops the campaign on specific dates, optional) and a sequence (flow/workflow, this is a tree like structure that defines a sequence of LinkedIn and non LinkedIn based actions that the senders perform on the leads over time, following the defined graph structure and order as well as delays between the consecutive actions). Campaigns are the main structure and functionality of HeyReach. They can be in one of the following statuses/states:

```
DRAFT - The campaign is is still being configured. Some settings might still not be configured properly. A campaign is in draft status before it is started. After starting it, the campaign cannot go back to this status.
IN_PROGRESS - The campaign is currently running and executing actions. The campaign can also be in this status, but the working hours (according to the schedule) might not be active at the moment. This means the actions will resume when the next cycle of the schedule starts. However the IN_PROGRESS status is maintained.
PAUSED - A campaign was paused by a user. The campaign is not executing any actions in this state. In this state the campaign can be edited (but the structure of the sequence tree cannot change, only payloads inside the seuqence nodes). The campaign can be resumed from this state by the user.
FINISHED - A campaign that has process all of the leads added to it will end in this status. This campaign cannot be resumed by the user, but the user can add more leads to the campaign and it will be resumend IN_PROGRESS.
CANCELED - This status is similar to the PAUSED status, however from here the campaign cannot be resumed. It's a terminal status and the user cancels the campaign when they wish to never run it again.
FAILED - This is a status that represents that something in the campaign has changed and it cannot run. The campaign must be edited before it can be resumed from this state. This usually means that all the senders of the campaign have been removed or disconnected.
STARTING - This is a temporary transitionary status that the campaign gets in when you start if (from a DRAFT) or resume it (from a PAUSED campaign). This status should last a few seconds.
SCHEDULED - This is a status similar to the DRAFT. The campaign goes into this status when you launc it from a DRAFT state with a start date in the future. This means the campaign will not run immediatelly, but will run on a given date (be automatically set IN_PROGRESS). This state is very similar to the draft, the campaign can be edited while in this state. It can also be manually launched before the start date by the user. The start date can also be removed in order for it to go back to draft or be launched immediately. To get into this state all the settings of the campaign must be configured and validated, because the campaign is suppose to start automatically.
```

After launching the campaign it can be tracked by it’s `progressStats`

```
{
	"totalUsers": 100, // The total number of leads in the campaign
	"totalUsersInProgress": 100, // Number of users currently inside the campaigns seuqence (they started, but still haven't finished the whole flow)
	"totalUsersPending": 100, // Number of leads that have not yet entered (started) the seuqence
	"totalUsersFinished": 100, // Number of leads that have finished the sequence successfully
	"totalUsersFailed": 100, // Number of leads that have failed somewhere in the sequence, they have not finished the sequence successfully
	"totalUsersManuallyStopped": 100, // Number of leads that have been stopped by the user (inside or before starting the sequence)
	"totalUsersExcluded": 100, // Number of leads that have been excluded from the campaign by one of the exclude parameters for the campaign
}
```

`heyreach campaigns list`

Use this command to list campaigns in a paginated fashion.

`heyreach campaigns get`

Use this command to get a specific campaign by ID

`heyreach campaigns create`

Use this command to create a campaign. You need to provide a valid campaign sequence, a list of sender/LinkedIn account IDs, a lead list ID, exclude options (including the exclude list id), campaign schedule and campaign start and end date. You can also create the campaign partially by providing only parts of these settings. The campaign will only be runnable if all the settings are configured and validated properly. This method creates a new campaign in the DRAFT status. You can run it afterwards with the `heyreach campaigns start` command and also can configure different settings individually with other methods from the `heyreach campaigns` commands. The method returns the id of the new campaign.

`heyreach campaigns create-from-template`

Creates a campaign using another campaign in the workspace as a template. This copies over all settings, including senders, schedule, sequence, exclude options. For the input you pass the id of the campaign that is used as a template and as output you get the id of the new campaign. Only non draft campaigns can be used as templates, as they are fully configured.

`heyreach campaigns get-sequence`

Use this command to get the sequence (workflow/flow) of a campaign.

`heyreach campaigns start`

Use this command to start a DRAFT campaign. If the campaign is not properly configured, an error is returned.

`heyreach campaigns pause`

Use this command to pause an ongoing (running, IN_PROGRESS) campaign.

`heyreach campaigns resume`

Use this command to resume a paused (stopped, PAUSED) campaign.

`heyreach campaigns leads`

Use this command to get leads in the campaign. Only leads that have been assigned to a sender and started in the flow will be displayed. Leads can be in different states:

```
Pending - Not yet started in the sequence, no action taken
InSequence - Somewhere inside the sequence, started, but not finished yet, and also not failed, still has actions to do
Finished - Finished the sequence successfully, this lead has no more actions to take.
Paused - A lead that was stopped by the user (it was pending or in progress previously)
Failed - A lead that has failed at some step of the sequence. No actions will be taken for this lead unless it is restarted in the sequence or it retries the last action on demand.
Excluded - A lead that was excluded by the exclude settings of the campaign. This lead will not take part in the sequence
```

Additionally the lead can have a connection and message status. These statuses indicate if the lead is connected on LinkedIn with the assigned sender from the campaign. Same for having a conversation. The `leadConnectionStatus` can be `None, ConnectionSent or ConnectionAccepted` . The `leadMessageStatus` can be `None, MessageSent, MessageReply` . These indicate the stage at which the lead is, do we have a connection with them and are we having a conversation with them.

Leads can fail at some step of the campaign sequence. The error code gives information about the reason for this failure. Below the error codes are listed.

```jsx
Unknown - Unknow error
LeadDeletedFromList - The lead was removed from list/campaign
TooManyRetries - Action was retried multiple times and failed with no other explanation
CannotSendMessage_Timeout - Message seding attempted but failed with timeout. Resend is not attempted automatically to avoid duplicate messages
FailedToMatchLeadToLinkedIn_TooManyRetries - The lead was imported with a URL that HeyReach was not able to match to an existin LinkedIn person
BlockedByRecepient_CannotSendInMail - The lead has blocked the sending account so an inmail message cannot be sent
CannotSendInMail_Timeout - Inmail message seding attempted but failed with timeout. Resend is not attempted automatically to avoid duplicate messages
AlreadyAConnection - A connection request cannot be sent to a person that you are already connected to
TryingToResendConnectionRequestTooSoon - After a previous connection request is withdrawn at least 21 days need to pass before sending a new connection request to the same person
RemovedAccountFromCampaign - The sender was removed from the campaign
NoInMailCreditsRemaining - No more inmail credits remaining for this month
CannotViewLeadProfileOrLeadDoesnotExist - Cannot open the profile URL that was provided when the lead was imported. Cannot match the lead with a LinkedIn person
CannotViewLeadProfile - Cannot open the profile URL that was provided when the lead was imported. Cannot match the lead with a LinkedIn person
FailedToSendConnection - Unknown error when sending a connection request
CannotSendMessageToIndirectConnection - Messages can only be sent to 1st degree connections
Deleted - Lead was removed from campaign/list.
DeletedAccount - Sender was deleted from campaign and workspace
StoppedRequestedByUser - A user stopped this lead
Unknown_ErrorCode_19 - Unknown error
LeadBlockedByRecipient - The sender has blocked this lead so a message cannot be sent
CustomProxyNotWorking - Problem with proxy that was provided by user
HeyReachProxyNotWorking - Problem with proxy that was provided by HeyReach
ConnectionRequestAlreadySent - Cannot send a new connection request if there is already a pending one
FailedToCheckConnectionStatus - Fail occured during check of whether the lead and sender are connected
FailedToCheckIfConversationExists - Fail occured during check for an existing conversation between lead and sender
ConversationExists - Cannot send connection request if a conversation exists between lead and sender (possible on LinkedIn, but leads to misunderstandings)
FailedToCheckIfConversationHasReply - Fail occured during check for a reply in a conversation between lead and sender
LinkedInAccountEmailNotVerified - The sender email address is not verified on LinkedIn, so LinkedIn blocks them from sending connection requests
ExcludedLeadInOtherCampaign - Excluded by campaign exclude options
ExcludedLeadInExcludeList - Excluded by campaign exclude options
ExcludedLeadHasOtherConversation - Excluded by campaign exclude options
ExcludedContactedFromSenderInOtherCampaign - Excluded by campaign exclude options
NoInMailPermission - Sender has no permisison to send inmails to this lead. This is a Sales navigator permission on LinkedIn
FailedToCheckIfOpenProfile - Fail occured during check for open profile of the lead
CannotViewProfileDoesnotExist - Cannot open the profile URL that was provided when the lead was imported. Cannot match the lead with a LinkedIn person
InstantlyMissingKey - Instantly API key missing
InstantlyInvalidKey - Instantly API key is invalid
InstantlyUnknownError - Unknow error during Instantly step/action
FindEmailUnknownError - Unknow error during find email step/action
FailedToEnrichEmailInvalidUrl - Invalid profile URL provided for lead. Cannot enrich email
FailedToEnrichEmailNoMoreCredits - No more credits available
FailedToEnrichEmailCreditsBlocked - No more credits available
InstantlyMissingEmail - Cannot send lead to Instantly campaign with no email address
SmartLeadMissingKey - SmartLead API key missing
SmartLeadMissingEmail - Cannot send lead to SmartLead campaign with no email address
SmartLeadInvalidKey - SmartLead API key is invalid
SmartLeadUnknownError - Unknow error during Instantly step/action
InstantlyNoAccessToList - Cannot access list in Instantly. List was deleted or changed in some way
InstantlyNoAccessToCampaign - Cannot access campaign in Instantly. Campaign was deleted or changed in some way
InstantlyLeadLimitReached - Cannot send any more leads to Instantly. The lead limit in Instantly was reached
AccountUnderReview - LinkedIn account is under review by LinkedIn. Cannot perform actions at the moment
BisonMissingApiKey - EmailBison API key missing
BisonMissingEmail - Cannot send lead to EmailBison campaign with no email address
BisonInvalidKey - EmailBison API key is invalid
BisonCreateLeadFailed - Unknown error when creating lead in EmailBison
BisonAddLeadToCampaignFailed - Unknown error when adding lead in EmailBison campaign
BisonUnknownError - Unknow error during Instantly step/action
BisonMissingBaseUrl - EmailBison base URL missing
```

`heyreach campaigns campaigns-for-lead`

Get campaigns for a given lead. The lead can be passed by ID, a LinkedIn profile URL or email address.

`heyreach campaigns add-leads`

Add new leads to a campaign. Mandatory fields are the LinkedIn profile URL, first name and last name of the lead. Other optional parameters can be passed. Additionally custom variables/fields can be sent for each lead. These are key-value pairs that can be used inside the message steps of the campaign sequence to personalize the message for each lead.

`heyreach campaigns stop-lead`

Allows you to stop a lead in the sequence. This will set the lead as paused and no further actions will be taken.

`heyreach campaigns update-settings`

Update settings of a draft, scheduled or paused campaign. This allows you to configure campaign exclude options, campaign name and lead list (on draft and scheduled campaigns).

`heyreach campaigns update-sequence`

Allows you to update the campaign sequence. A valid sequence object must be provided. The sequence can be fully modified on draft and scheduled campaigns, but other statuses (paused), the campaign sequence structure must remain the same and only the delays between actions as well as the payloads of the individual sequence nodes can be edited. This is done because some leads will already be inside the sequence so changes will break this flow for them or historic tracking will be lost for actions that are no longer part of the new sequence. So this is not supported.

`heyreach campaigns update-accounts`

Update the senders/LinkedIn accounts in the campaign. Only properly connected accounts (with valid authentication) can be used in campaigns.

`heyreach campaigns update-schedule`

Allows you to update campaign working hours, active day and start and end date (for draft and scheduled) of a campaign.

### Inbox

`heyreach inbox conversations`

List all conversations in your workspace in a paginated manner

`heyreach inbox chatroom`

Get a specific conversation/chatroom with it’s messages

`heyreach inbox send-message`

Send message to a specific conversation/chatroom.

`heyreach inbox set-seen`

Mark a conversation as seen or unseen.

### Leads and Tags

Leads are people who are added to HeyReach and are contacted and outreach by the campaigns. these leads are organized in lead lists. Tags are a tool for easier management of leads. The tags are user created and contain a descriptive name. They can be assigned to or removed from a lead.

`heyreach leads get`

Search for a lead by id, LinkedIn profile URL or email

`heyreach leads get-tags`

Get tags for a lead by id, LinkedIn profile URL or email.

`heyreach leads add-tags`

Assigns tags to a lead.

`heyreach leads replace-tags`

Replaces/removes tags from a lead.

### LinkedIn Accounts / Senders

`heyreach li-accounts list`

List all senders. The senders can be in different states determined by these fields:

```
{
	"isActive" = true, // the account is part of an ongoing (IN_PROGRESS) campaign
	"authIsValid" = true, // shows if the account is properly authenticated/connected to HeyReach
	"isValidNavigator" = true, // shows if the account's Sales Navigator plan is properly authenticated/connected to HeyReach,
	"isValidRecruiter" = true, // shows if the account's Recruiter plan is properly authenticated/connected to HeyReach
}
```

`heyreach li-accounts get`

Get a specific sender by ID.

### Lead lists

Lists in HeyReach represent an organizational resource that group together leads or companies. Lead lists are the primary structure and can be used in campaigns.

`heyreach lists list` 

List all the lead and company lists in you workspace.

`heyreach lists get`

Get a specific list by ID.

`heyreach lists create`

Create an empty list.

`heyreach lists custom-fields`

Returns a list of names of all custom fields present in the list. Values for these custom fields can be missing for some leads of the list. Custom fields are only present in lead lists and not in company lists.

`heyreach lists leads`

Get all leads in a lead list.

`heyreach lists companies`

Get all companies in a company list.

`heyreach lists add-leads` 

Add leads to an existing lead list. If a lead already exists in the list they will be updated. You can provide custom fields for each lead as key-value pairs.

`heyreach lists delete-leads`

Delete leads from a lead list by lead ID.

`heyreach lists delete-leads-by-url`

Delete leads from a lead list by lead LinkedIn profile URL.

`heyreach lists lists-for-lead`

List all the lead lists a lead is a part of. You can search by lead ID, LinkedIn profile URL or email address.

### My Network

`heyreach my-network get`

Lists the first degree connections of a sender.

`heyreach my-network is-connection`

Checks if a lead and sender are first degree connections (connected).

### Stats / Analytics

`heyreach stats overall`

Retrieves analytics data for the workspace. This includes overall stats for the whole workspace in a given time range, stats for each day in the time range and per campaign stats. You can filter by the start and end date, campaign IDs or sender IDs. The analytics contain counts about number of actions taken for each type (connections sent, messages sent, inmails sent, follows, profile views) as well as events that occurred as a result such as replies, connections accepted, acceptance rate, reply rate.

`heyreach stats by-campaign`

Similar to `stats overall` but provides more detailed data on a day by day basis for given campaigns.

### Blacklist

The blacklist is a workspace-wide exclusion list of leads (people) and companies. Blacklisted leads are never contacted by any campaign in the workspace, and leads working at a blacklisted company are excluded as well. Leads can be identified by LinkedIn member ID, LinkedIn profile URL, email address or full name; companies by LinkedIn company URL or name. Entries added by URL or email first go through a matching phase where HeyReach resolves them to an actual LinkedIn profile or company. Each entry has a `matchingStatus`:

```
Matching - The entry is still being resolved to a LinkedIn profile or company
Matched - The entry was resolved and is actively excluding a specific profile or company
NotFound - The entry could not be resolved. Name-only entries still exclude leads by case-insensitive name match
```

`heyreach blacklist leads`

List blacklisted leads in a paginated fashion. You can filter by a search keyword (name, profile URL or email) and by matching status.

`heyreach blacklist companies`

List blacklisted companies in a paginated fashion. You can filter by a search keyword (name or URL) and by matching status.

`heyreach blacklist add-leads`

Add one or more leads to the blacklist. Use `--profile-urls`, `--emails` or `--linkedin-ids` to add one entry per value, or `--body` with a JSON `leads` array to combine several identifiers (linkedInProfileId, profileUrl, email, fullName) for the same person. A LinkedIn member ID matches exactly and skips the matching phase. The response reports how many entries were added, duplicates, validation errors, and the entry ID for every input so it can be removed later.

`heyreach blacklist add-companies`

Add one or more companies to the blacklist. Use `--urls` or `--names` to add one entry per value, or `--body` with a JSON `companies` array to combine url and name for the same company.

`heyreach blacklist remove-leads`

Remove leads from the blacklist by blacklist entry ID (as returned by `blacklist leads` or `blacklist add-leads`).

`heyreach blacklist remove-companies`

Remove companies from the blacklist by blacklist entry ID (as returned by `blacklist companies` or `blacklist add-companies`).

### Webhooks

Webhooks are a system for sending programmatic notifications when events occur in HeyReach. Users can set up webhook listeners and provide the URL so HeyReach sends automatic updates to that URL.

`heyreach webhooks list`

List all webhooks set up for the workspace.

`heyreach webhooks get` 

Get a specific webhook by ID.

`heyreach webhooks create` 

Create a webhook. You can provide one or multiple campaign IDs to only get events that are related to those campaigns. Id the campaignIds field is set as empty or null, events will be triggered for all campaigns. Below are the events that you can subscribe to for a webhook.

```jsx
CONNECTION_REQUEST_SENT - A connection request was sent in a campaign
CONNECTION_REQUEST_ACCEPTED - A connection request was accepted in a campaign
MESSAGE_SENT - A message was sent in a campaign
MESSAGE_REPLY_RECEIVED - A message reply was received in a campaign
INMAIL_SENT - An Inmail message was sent in a campaign
INMAIL_REPLY_RECEIVED - An inmail reply was received in a campaign
FOLLOW_SENT - A lead was followed in a campaign
LIKED_POST - A post was liked via a campaign
VIEWED_PROFILE - A profile was viewed in a campaign
CAMPAIGN_COMPLETED - A campaign finished
LEAD_TAG_UPDATED - A lead's tag was updated
EVERY_MESSAGE_REPLY_RECEIVED - A reply was received. This reply doesn't have to be related to a campaign, it can just happen in the inbox
```

`heyreach webhooks update`

Update a webhook. You can also activate or deactivate a webhook to stop it from listening for events without deleting it.

`heyreach webhooks delete`

Deletes an existing webhook by ID.

### Workspaces

This section uses a separate organization level API key which is different from the API key used for other methods which are for a specific workspace in the organization. This methods are used to manage organization level resources and mostly focuses on user, workspace and API access management across the organization.

`heyreach workspaces list`

List all available workspaces in the organization.

`heyreach workspaces create`

Create a new workspace in the organization. Takes in workspace name and a LinkedIn account seat limit. If the limit is left null no limit is imposed.

`heyreach workspaces update`

Similar to create, but updates an existing workspace.

`heyreach workspaces users` 

Lists all users in the organization with their roles. Also lists invitations that have not been accepted by users yet.

`heyreach workspaces workspace-users`

Lists all users in a given workspace. Lists the user’s permissions for that workspace.

`heyreach workspaces get-user`

Get a specific user by ID.

`heyreach workspaces api-keys`

List api keys for the workspace. Every workspace can have an API key for the HeyReach API, which can be used by the CLI as well. Additionally there are dedicated API keys for N8N, Make, Zapier integrations that offer further automations and integrating with other tools. Finally there is an MCP API key for use in LLMs.

`heyreach workspaces create-api-key`

Creates an API key for a given workspace. The API key can be for the public API (and CLI), MCP, N8N, Make or Zapier. Organization level API keys cannot be generated by this method. They can only be created inside the application.

`heyreach workspaces invite-admins`

Used to invite a new user to the organization in the Admin role. This user is part of all workspaces in the organization.

`heyreach workspaces invite-members`

Used to invite a new user to the organization in the Member role. This user can be part of one or multiple workspaces in the organization.

`heyreach workspaces invite-managers`

Used to invite a outside collaborator to one or more workspaces in you organizations. Managers are users that exist in HeyReach, but in another organization. You can invite them into you workspaces in order to let them manage certain resources like campaigns and inbox conversations. If the invited user is not an existin user in HeyReach the invite process will fail.

### Utilities

`heyreach version`

Check version of HeyReach CLI

`heyreach update`

Update version of HeyReach CLI