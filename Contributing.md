### Test
You can help us by logging any [issues](../issues) you find. As a small team, prioritization is critical, so knowing which issues are impactful for many users can help us with that prioritization.

### Spread the word
You can help by telling your friends, or discussing our features in a forum or on reddit, twitter, quora, etc. You can write a blog post or make YouTube video. If you do, then send a link to our email, and we will publish it too.  

### Documentation
We need concise explantions with .gifs /screenshots /videos. And content for Tooltips in the app. (And invisible Tags & alternative names of the features for search, multi-language)

### Translation
You can help us to translate ImprovedTube. Please, check [the wiki page](Translations).

### Donate
We are volunteers. ImprovedTube is made out of love for our users. Your happiness is the currency of our hearts. We dare to keep ImprovedTube open-source & free, despite it is still a lot of work, that won't stop while YouTube releases updates.

* [Bitcoin](https://bitcoin.org/): 144kqL6nGEQtVL3QCdADY4EtduZ95Vu1pL
* [Ethereum](https://ethereum.org/): 0xf6E03Ffa6B04c972C45c91D6Bc449Be81E1C527c
* [Stellar](https://www.stellar.org/): GC25BRDKV5HIJX4IZJXFNKG5PWEPZX56NZKTDJ5YCR4O6YY7Y3M2JL65
* [BitcoinCash](https://www.bitcoincash.org/): qqseudey582dz72l23nspw0ch8ezlgty25jpqjdkun

### Develope / code
- [ ] [**Bugs, ordered by activity**](https://github.com/code-for-charity/ImprovedTube-for-YouTube/issues?q=label%3Abug+sort%3Acomments-desc+is%3Aopen+-label%3A_+)    <del> (also linked in [readme.md#to-do](https://github.com/code-for-charity/ImprovedTube-for-YouTube#-to-dolist) + precisely: [wiki/todo](https://github.com/code-for-charity/ImprovedTube-for-YouTube/wiki/Todo)  )</del> 
   - [ ] Advanced: [label:important]([https://github.com/code-for-charity/ImprovedTube-for-YouTube/labels/important](https://github.com/code-for-charity/ImprovedTube-for-YouTube/issues?q=is%3Aopen+label%3Aimportant+sort%3Aupdated-desc)) & Pinned issues (meaningful).   
     - [ ] Feature Requests (especially: [#Set-and-forget](https://github.com/code-for-charity/ImprovedTube-for-YouTube/issues?q=is%3Aopen+label%3A%22Set+%26+forget+%28automatic+feature%29%22+sort%3Aupdated-desc), [#Plan](https://github.com/code-for-charity/ImprovedTube-for-YouTube/issues?q=is%3Aopen+label%3A%22%F0%9F%A7%A9Plan+ready%22+sort%3Aupdated-desc), [#Unique](https://github.com/code-for-charity/ImprovedTube-for-YouTube/issues?q=is%3Aopen+label%3A%E2%9C%B0Unique+sort%3Aupdated-desc), [#Should be crowdsourced](https://github.com/code-for-charity/ImprovedTube-for-YouTube/issues?q=is%3Aopen+sort%3Aupdated-desc+label%3A%22Should+be+crowdsourced%22), ... )

- Use our locale.py to add / change the human language in the extension

   - [Updating the name or value of a feature of option in our menu? ‐ Import people's old storage!](https://github.com/code-charity/youtube/wiki/Updating-the-name-or-value-of-a-feature-of-option-in-our-menu%3F-%E2%80%90-Import-people's-old-storage!) 

- We have some [global variables & regex](https://github.com/code-charity/youtube/blob/bdc9e0ea6d8113d3514ef22f8657473ae9622032/js%26css/web-accessible/core.js)

- We [observe the DOM](https://github.com/code-charity/youtube/blob/bdc9e0ea6d8113d3514ef22f8657473ae9622032/js%26css/web-accessible/functions.js) for changes to apply features as soon as certain elements appear 

- We have our extension popup's GUI & re-purposable functions in our little library [Satus.js](https://github.com/code-charity/SATUS) 

- We [react to settings changing immediately](https://github.com/code-charity/youtube/blob/bdc9e0ea6d8113d3514ef22f8657473ae9622032/js%26css/web-accessible/core.js#L168), so that we can call the feature before the next page-reload (or possibly an introductiory animation, or undoing a feature that's switched off)   

## Developer convenience (/Efficiency /Methods)
 - **Testing Browser-Extension changes with 1 click**: [Extension Reloader](https://chrome.google.com/webstore/detail/extensions-reloader/fimgfedafeadlieiabdeeaodndnlbhid) & enable the option to reload the current tab too & set a nice shortcut like `alt`+`E` chrome://extensions/shortcuts <br>
   - Alternatively fully automatic: https://github.com/rubenspgcavalcante/webpack-extension-reloader 
 - [ ] [Build script](https://github.com/code-for-charity/ImprovedTube-for-YouTube/blob/master/py/building%20for%20browser%20stores.md) (old) 
   -  + [ ] store APIs / github actions/workflows + auto testing [#842](https://github.com/code-for-charity/ImprovedTube-for-YouTube/issues/842)
 
- Depending what feature you work on : https://github.com/kdzwinel/DOMListenerExtension,  https://chrome.google.com/webstore/detail/visual-css-editor/cibffnhhlfippmhdmdkcfecncoaegdkh, https://chrome.google.com/webstore/detail/editthiscookie/fngmhnnpilhplaeedifhccceomclgfbg

- **Q:** "Youtube runs up to 3 GUI versions at once, depending what account i use..."  
   - **A:** "They might only test changes could be permanent."
       - **Remedy**:  we always have the option to sensitively offer GUI on top of Youtube, instead of fiddling to integrate our's:   CSS position:fixed or sticky)

---

  - <h4>"Debate: Predicting Youtube-DOM changes?"</h4>   The important CSS IDs (& pathes) _should_ stay the same in all current & future YouTube.  <br> Yet, we _could_ predict how Youtube might be renaming some still...  An Extension could even search for new names if old ones disappear. More over, regEx can be cheap & even CSS allows some wildcards / 'regular expressions'  *= ^= $= <br> 

    - An editor to compare 3 Versions: [Download](https://web.archive.org/web/20181221013311/http://coodesoft.com/)  ([Alternatives@Wikipedia](https://en.wikipedia.org/wiki/Comparison_of_file_comparison_tools#Compare_features))  <br> (Some YouTube versions:  [archive.org/2021/youtube](https://web.archive.org/web/20211110155759id_/https://www.youtube.com/watch?v=jNQXAC9IVRw), [2020](https://web.archive.org/web/20201110155759id_/https://www.youtube.com/watch?v=jNQXAC9IVRw), [2019](https://web.archive.org/web/20191110155759id_/https://www.youtube.com/watch?v=jNQXAC9IVRw)) <br> <img width="550" src="https://camo.githubusercontent.com/c080b592e64dd16196cee0a1e22f0327678cf5292aa18fa7e5b9c43d2ec76bb0/68747470733a2f2f7765622e617263686976652e6f72672f7765622f3230313731303136303232363238696d5f2f687474703a2f2f636d70702e636f6f6465736f66742e636f6d2f6173736574732f696d616765732f436f6d706172652b2b5f337761795f6d657267652e706e67">

---

### GitHub in general:
- Pull Requests by command-line: `gh pr create --base master --title "my PR" --body "fixing..."`   
       - Alternatively:    `hub pull-request` acts as a wrapper for `git`) https://github.com/github/hub
           - (Or if you hate all Pull Requests, we might allow you to make commits after a few PRs)