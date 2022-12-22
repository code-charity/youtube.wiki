### Testing
You can help us by logging any [issues](../issues) you find. As a small team, prioritization is critical, so knowing which issues are impactful for many users can help us with that prioritization.

### Documentation
 +Videos / screenshots +Content for Tooltips +Tags for search (multilanguage)

### Translation
You can help us translate ImprovedTube into your language. Please, check [the wiki page](Translations).

### Promote
You can write a blog post or make YouTube video. If you did it, then send a link to our email, and we will publish it on the GitHub page. Also help get the word out by telling your friends, or discussing it on a forum you frequent.

### Donate
We are volunteers. ImprovedTube is made out of love for our users. Your happiness is the currency of our hearts. We dare to keep ImprovedTube open-source and free, despite it is still a lot of work, that won't stop while YouTube releases updates.

* [Bitcoin](https://bitcoin.org/): 144kqL6nGEQtVL3QCdADY4EtduZ95Vu1pL
* [Ethereum](https://ethereum.org/): 0xf6E03Ffa6B04c972C45c91D6Bc449Be81E1C527c
* [Stellar](https://www.stellar.org/): GC25BRDKV5HIJX4IZJXFNKG5PWEPZX56NZKTDJ5YCR4O6YY7Y3M2JL65
* [BitcoinCash](https://www.bitcoincash.org/): qqseudey582dz72l23nspw0ch8ezlgty25jpqjdkun

### Development
- Our [most frequent bugs](https://github.com/code-for-charity/ImprovedTube-for-YouTube/issues?q=label%3Abug+sort%3Acomments-desc+is%3Aopen+-label%3A_+)    <del> (also linked in [readme.md#to-do](https://github.com/code-for-charity/ImprovedTube-for-YouTube#-to-dolist) + precisely: [wiki/todo](https://github.com/code-for-charity/ImprovedTube-for-YouTube/wiki/Todo)  )</del> 
  - Advanced: [label:important](https://github.com/code-for-charity/ImprovedTube-for-YouTube/labels/important) & Pinned issues (meaningful).   
    - Feature Requests: The best ones are labeled  [#Set-and-forget](https://github.com/code-for-charity/ImprovedTube-for-YouTube/labels/Set%20%26%20forget%20%28automatic%20feature%29), [#Plan](https://github.com/code-for-charity/ImprovedTube-for-YouTube/labels/%F0%9F%A7%A9Plan%20ready), [#Unique](https://github.com/code-for-charity/ImprovedTube-for-YouTube/labels/%E2%9C%B0Unique), ... 

**Adding features:**
<del><b> Bug fixing: </b> 1. Find a broken feature
2. Open the [youtube-scripts.js](https://github.com/code4charity/YouTube-Extension/blob/master/youtube-scripts.js)
3. Find the first comment "_TABLE OF CONTENTS_" (the list of features below is in the same order as the ImprovedTube settings)
4. Use the search function in your text editor and find the feature you want (eg "_2.1.1 Player size_")
5. ...  </del>
#### Development Resources / Convenience 
 - Probably use a JS IDE
 - Save some clicks while Testing Browser Extensions (reloading quickly): [Extension Reloader](https://chrome.google.com/webstore/detail/extensions-reloader/fimgfedafeadlieiabdeeaodndnlbhid) (Enable the option to reload the current tab too) _( - Alternatively: Fully automatic: https://github.com/rubenspgcavalcante/webpack-extension-reloader )_
   - You can save clicks for Github Pull Requests too with the command:  `gh pr create --base master --title "my PR" --body "fixing..."`   ( alternatively:    `hub pull-request` acts as a wrapper for `git`)


 - more: 
   - [ ] Staying ahead of changes: Comparing 3 Versions.  -  The important CSS IDs (& pathes) _should_ be the same in all current & future YouTube.
Yet, where necessary, we could predict some changes or support parallel version  ( Our code could automatically search the DOM for new names when old ones disappeared. And CSS allows wildcards & some "regular expressions" *= ^= $= .)  <br> <img width="500" src="https://camo.githubusercontent.com/c080b592e64dd16196cee0a1e22f0327678cf5292aa18fa7e5b9c43d2ec76bb0/68747470733a2f2f7765622e617263686976652e6f72672f7765622f3230313731303136303232363238696d5f2f687474703a2f2f636d70702e636f6f6465736f66742e636f6d2f6173736574732f696d616765732f436f6d706172652b2b5f337761795f6d657267652e706e67">  <br>  [[Download]](https://web.archive.org/web/20181221013311/http://coodesoft.com/) ([Alternatives@Wikipedia](https://en.wikipedia.org/wiki/Comparison_of_file_comparison_tools#Compare_features)) (Some YouTube versions:  [archive.org/2021/youtube](https://web.archive.org/web/20211110155759if_/https://www.youtube.com/watch?v=jNQXAC9IVRw), [2020](https://web.archive.org/web/20201110155759if_/https://www.youtube.com/watch?v=jNQXAC9IVRw), [2019](https://web.archive.org/web/20191110155759if_/https://www.youtube.com/watch?v=jNQXAC9IVRw))<br> Or we could start with a XML database or command-lines to filter (=mark reliable), (part of) what (pathes, lines, IDs / classes) didn't change 
