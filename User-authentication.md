The user authentication starts very simply with an sms. The key reason behind it is: it was simple to get started, everybody is used to it. there is no issue with forgotten password. so less customer support for forgotten password and no recovery really needed.

The downside of this approach is that this has a low security, this is subject to a sim-swap. While most people would only have a few dollars to dozen of dollars in their wallet, it's likely in the future that some people will have larger balance in their wallet, and so protecting their account is paramount.

Here is a non-exhaustive list of things that should be improved:
- Adding an alternative way of login that would not rely on phone number. this would typically be an email.
- Adding 2fa options. Google authenticator is the most obvious solution, but we could have email when using sms, or sms when using email. 
- Sending an email when a new login occurs. We may want to refrain on doing that with sms because the cost per sms is high.
- Token on the mobile app should be rotated. Also they should be placed in secured storage.
- Each user should have a list of token associated with his account, such that a particular token could be deactivated if needed.
- We need to have a way from the galoy-admin panel to be able to reset a 2fa, and reset a password. we need to think about what the procedure for this should typically be.
- There is a level 1/ level 2 in the app with some restriction for level 1 in term of how many sats can be sent/day. We should have a way to send an ID number to be able to upgrade from level 1 to level 2.

Some FAQ that might arises:

- Why we want to build that in an open source fashion and try to not depend on third party library?
Because we want anyone to deploy their solution and it should fully relies on FOSS at least to have all the basic functionality. Note that we currently don't respect this rules currently as we have a dependency on twilio for sending the text. 

- Do we need access token + refresh token?
I don't think this is needed. This dual token architecture seems very useful for when there is an authentication server that is independent from other resources, and when we don't want the round trip to the auth server for every request. like in the cloud for instance. on our end, we pull the user data for every request this user is making, so having a refresh seems superfluous.