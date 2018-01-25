## Navigation
<table>
<tr><td><b>Functionality</b></td></tr>
<tr><td>Functionality overview</td></tr>
<tr><td>Smart contract functionality</td></tr>
<tr><td>Server functionality</td></tr>
<tr><td>Client functionality</td></tr>
</table>

## In short
The premise of Neoblog is to provide a blogging platform where the user will be rewarded for the content provided.  
The user will be able to post both free and paid (monetised) content.  
Consumers will be able to send payments to unlock paid content. A consumer will also be able to reward the user with a little extra when liking a post.

## Reward structure
The consumers of the content will provide the user with rewards. These rewards will come in the form of payments on the Neo blockchain (in GAS, but ideally a token of our own).  
Consuming the paid content will obviously require a payment before accessing the content. Another reward method would be _liking_ (or in other words: approving) the posted content, free or paid, which will also provide the user with a small compensation.  
Whether the amount of likes for a user should be held into account in an _influence_ type of rate is still up for contention.

Free content will be visible to everyone, and will provide new consumers with a sample of the user's content. A consumer should be able to determine whether a paid post is worth consuming, so the title and a part of the content should be visible at all times.

**Making sure this doesn't turn in a project where clickbait runs rampant should be top priority.**

Whether a post should be paid or free will always be prompted per post and will always be optional. But if the option _is selected_, the smart contract will determine whether that post is actually eligible for monetisation. The smart contract will hold a user to a ratio of free-to-paid content that will be recorded and stored on the Neo blockchain.

Monetising a post will thus be an optional parameter when the post will be published to the smart contract, but we want to make sure that a user can't easily predetermine what posts will be paid posts or not.  
This is why the smart contract will hold extra parameters into consideration, next to the ratio:
- Posts under a certain character limit should not be taken into account when calculating
- There should be a certain level of randomness to the enabling of monetisation
- The current ratio of a user will only be recalculated when a post is actually marked for monetisation

To provide counterbalance to the points above, it appears logical that the ratio should be (significantly) in favour of paid content. A suggested balance would be 1 free post per 4 paid posts, resulting at a 80% monetisation ratio.

## Storage of posts
### Free posts
### Paid posts