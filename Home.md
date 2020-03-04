
tl;dr;
Brain dump of where we are, and Mike's guesses...

Primary Issue: 1 of 3 test accounts failing
Two of the three tested policies (one Lloyds, one Halifax) are working fine, all the way through.
However one is consistently failing.
This is evidenced on our CWA with a "Our service isn't available at the moment" message.
I am not familiar with that message - UI boilerplate..?
Raj sees the 500 response in the Splunk logs
More specifically when Tom Groves ran this with dev tools on, he is getting a 500 response from the API but, bizarrely, the response body is correct, with a properly generated token of some sort in it.
Mike's theories at the moment, and reasons why they cannot be true:
the claims API is responding correctly but then DataPower is erroring when signing and encrypting the returned object << however Rag sees 500 records in the public API Splunk logs
the OCIS call made by the claims API is erroring but somehow there is route through the code that causes a ctx.response.body to be written anyway << could not find this route


Secondary Issue: Direct Postman calls to Claims API all failing
Raj was testing the claims API with direct Postman calls supplied by Amir;
Initially he was getting a 500 error Bad Request "your request is syntactically incorrect" message
Meanwhile UI calls to the same API were fine (these must have been the OK policies above)
The URL request he was making was OK, and the error message did seem to be one of ours...
... so I assumed it was reporting back an OCIS error (this fits the code)
Alas we had no access to the OCIS requests - we do not log them outbound and Raj cannot see their logs
 So I developed a pet theory that it was to do with the pathfinder JWT data (aka bearer token in Postman).
Looking at these (I'll post all the details soon) the token he was using had an array of 'external id's for the customer - I always thought there would be only one;
Then there is the line of code: fpr-api-scv : claims-session.js line 43: 
const ocisPartyId = ctx.state.identity.customer.externalId;

Is it possible that the array is been passed to ocisPartyId and hence the 'syntactically incorrect' error message?

So I tried various versions of the bearer token and, indeed, when only a single externalId exists, we do not get the 'Bad request' error - instead we get different 500's complaining about no data
That is good as it probably means the the external id and policy numbers I was using were rubbish
Mike's theory  #99: Could this also explain the primary issue - could we take a look at the OCIS response for the three test accounts and see if the failing one (only) has multiple external id's...?


Next Steps
Alas:

I cannot get onto the network on my Mac
I do not have the chat history from last night
So next stesp would be to verify all the things I have said above:

for the primary issue we need to coordinate with Tom Groves in GI
for secondary issue, Raj is raring to go...
