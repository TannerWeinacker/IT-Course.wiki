# What is a server
A server is a Discord feature that provides a centralized place for friends to voice chat, instant message, and stream. 
## What are servers used for
Servers are a multiuser environment in which anyone who is invited to the server can join at any point in time
- Servers can be used for video/voice chat instead of a direct call or group call
- Servers provide a text channel in which everyone or certain roles can participate in
- Servers can be used for Gaming, School Clubs, Study Groups, Artists & Creators, and Local Communities
## What are the benefits of servers
- Servers can be used by game developers or local communities to organize meet-ups or provide updates
- In a server there can be roles to provide users with more control over the features of voice or text chats
- The server owner can decide who can invite users and can even remove users


# [[Create a Server]]
## Overview
In the overview section, this is where the user would change the name of the server or the server image. The overview section also allows the owner to make an inactive channel and set a channel for system messages.
## [[Roles]]
Roles are a way to organize members and assign permissions
## Safety Setup
The Safety Setup section provides further security when allowing users to message or use moderator actions
### Verification Level
The server owner can set up a verification level, requiring members to meet prerequisites before they can message in text channels or initiate direct messages with other members.
- None: Unrestricted access for any member, no verification is required.
- Low: Users' email must be verified on their Discord account
- Medium: Must have a verified email as well as be registered on Discord for longer than 5 minutes
- High: Must have a verified email as well as be registered on Discord for longer than 10 minutes
- Highest: Must have a verified email, be registered for longer than 10 minutes, and have a verified phone number attached to their Discord account

***

### Require 2FA for moderator actions
Moderators for servers have privileges that normal members do not have access to.  
Moderators can:  
- Ban members
- Kick members
- Invite members
- timeout members
- Delete messages
Requiring two-factor authentication provides an extra verification step for users to authenticate their accounts. Providing another layer of security to assure the account is used by the correct individual.    
**Server owners can only change this setting if they have 2FA enabled for their account**

***

### Explicit Media Content Filter
Very similar to the explicit media content filter in the user settings, the server filter provides different layers of content filtering that can delete explicit content if enabled
- Disabled: No media will be scanned
- Medium: Media content sent by server members without a role will be scanned
- High: Every message sent by any member no matter the role will be scanned

***

### Raid Protection
Raid Protection is a beta feature (12/22) that prevents potential raids or other suspicious activity.  

**A raid is when an organized attack takes place on a Discord server. This will spam or send malicious activity to the server until the member accounts causing the raid are deleted or banned.**



***
***


## AutoMod
Set up Discord Bots to parse through text content to block messages, send alerts, or timeout members based on the bots that are set up

***

### Block Mention Spam
"Block messages with an excessive # of role and user mentions" 
- Block messages
- Send Alerts
- Timeout members

***

### Block Spam Content
"Monitor messages, Forum posts, and threads for potentially spammy content or activity"
- Block messages
- Send Alerts
- English only
This bot will clean up actual spam messages rather than just mentions.

***

### Commonly Flagged Words
"Flag messages that contain profanity and more"
- Block messages
- Send Alerts
- English only
Common Flagged words can take from a list of Profanity, Insults & Slurs, and Sexual Content.  
Flags can also be set for custom keywords. 
 
***

### Custom Keyword Rule
Create your own filter
- Block Messages
- Send Alerts
- Timeout members

Custom keywords are words or phrases as well as regex patterns.  

While you can block words, you can also specify words that can be used.  

You can use a wild card (*) at the beginning and end of each word for partial matching.   

These are comma-separated values.  


***
