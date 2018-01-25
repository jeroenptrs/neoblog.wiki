## In short
The premise of Neoblog is to provide a blogging platform where the user will be rewarded for the content he/she provides. The user will be able to post both free and paid content, the ratio of which will be enforced by the smart contract.  

### Reward structure
The consumers of the content will provide the user with rewards. These rewards will come in the form of payments on the Neo blockchain (in GAS, but ideally a token of our own).   Consuming the paid content will obviously require a payment before accessing the content. Another reward method would be _liking_ (or in other words: approving) the posted content, free or paid, which will also provide the user with a small compensation.

Free content will be visible to everyone, and will provide new consumers with a sample of the user's content. A consumer should be able to determine whether a paid post is worth consuming, so the title and a part of the content should be visible at all times.

**Making sure this doesn't turn in a project where clickbait runs rampant should be top priority.**

### Monetisation of posts
As previously stated, the smart contract will determine whether a post is eligible for monetisation. A user should be held to a ratio of free-to-paid content, enforced by the smart contract.

To make sure this ratio is entirely out of hands of the user, the calculation of this ratio should have several failsafes:
- Posts under a certain character limit should not be taken into account when calculating
- It should be possible to choose for 100% free content or a randomness of monetisation
- There should be a certain level of randomness to the enabling of monetisation
- Validation at creation should discourage unmotivated content, the user will not know whether the content is monetised or not
- To provide counterbalance to the points above, it appears logical that the ratio should be (significantly) in favour of paid content