## Browser Extension development

- ( [install from source](https://github.com/code-for-charity/ImprovedTube-for-YouTube/wiki/Z\)-Installation#install-via-source-code) )

- Check the [most frequent bugs](https://github.com/code-for-charity/ImprovedTube-for-YouTube/issues?q=label%3Abug+sort%3Acomments-desc+is%3Aopen+-label%3A_+)    (also linked in [readme.md#to-do](https://github.com/code-for-charity/ImprovedTube-for-YouTube#-to-dolist) + precisely: [wiki/todo](https://github.com/code-for-charity/ImprovedTube-for-YouTube/wiki/Todo)  )
  - **Advanced:** [label:important](https://github.com/code-for-charity/ImprovedTube-for-YouTube/labels/important) (critical architecture) & Pinned issues (meaningful).   
    - **Feature Requests:** The best ones (sometimes hard work) are labeled  [#Set-and-forget](https://github.com/code-for-charity/ImprovedTube-for-YouTube/labels/Set%20%26%20forget%20%28automatic%20feature%29), [#Plan](https://github.com/code-for-charity/ImprovedTube-for-YouTube/labels/%F0%9F%A7%A9Plan%20ready), [#Unique](https://github.com/code-for-charity/ImprovedTube-for-YouTube/labels/%E2%9C%B0Unique), ... 

### **Dev. convenience / structure**
 - Probably use a JS IDE

 - Save clicks while Testing (Reloading quickly): [Extension Reloader](https://chrome.google.com/webstore/detail/extensions-reloader/fimgfedafeadlieiabdeeaodndnlbhid) (1 Click instead of 2-5. Enable the option to reload the current tab too)  _( - Alternatively: Fully automatic: https://github.com/rubenspgcavalcante/webpack-extension-reloader )_
   - You can also save the clicks for a Github Pull Request with the commands:  `gh pr create --base master --title "my PR" --body "fixing..."`   alternatively:    `hub pull-request` (acts as a wrapper for git)  

- [Staying ahead of 3 Versions of anything](https://github.com/code-for-charity/ImprovedTube-for-YouTube/wiki/Staying-ahead-of-several-Versions-(If-ever.-be-it-YouTube-DOM-changes.-Or-repo-code))

**Adding features:**

<del><b> Bug fixing: </b> 1. Find a broken feature
2. Open the [youtube-scripts.js](https://github.com/code4charity/YouTube-Extension/blob/master/youtube-scripts.js)
3. Find the first comment "_TABLE OF CONTENTS_" (the list of features below is in the same order as the ImprovedTube settings)
4. Use the search function in your text editor and find the feature you want (eg "_2.1.1 Player size_")
5. ...  </del>



## Without code:
### Testing
You can help us by logging any [issues](https://github.com/ImprovedTube/ImprovedTube/issues) you find. As a small team, prioritization is critical, so knowing which issues are impactful for many users can help us with that prioritization.

### Translation
You can help us translate ImprovedTube into your language. Please, check [the wiki page](https://github.com/ImprovedTube/ImprovedTube/wiki/Translations).

### Promote
You can write a blog post or make YouTube video. If you did it, then send a link to our email, and we will publish it on the GitHub page. Also help get the word out by telling your friends, or discussing it on a forum you frequent.

### Donate
We are volunteers. ImprovedTube is made out of love for our users. Your happiness is the currency of our hearts. We dare to keep ImprovedTube open-source and free, despite it is still a lot of work, that won't stop while YouTube releases updates.

[How to use Bitcoin?](https://bitcoin.org/en/getting-started#start-section-1)
* [Bitcoin](https://bitcoin.org/): 144kqL6nGEQtVL3QCdADY4EtduZ95Vu1pL
* [Ethereum](https://ethereum.org/): 0xf6E03Ffa6B04c972C45c91D6Bc449Be81E1C527c
* [Stellar](https://www.stellar.org/): GC25BRDKV5HIJX4IZJXFNKG5PWEPZX56NZKTDJ5YCR4O6YY7Y3M2JL65
* [BitcoinCash](https://www.bitcoincash.org/): qqseudey582dz72l23nspw0ch8ezlgty25jpqjdkun