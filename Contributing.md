### Spreading the word
Please inform friends and people on reddit, twitter, quora, who look for something our features can do. 
And [discuss](/code-charity/youtube/discussions) with us.  
If you ever make a blog-post or video about our work, please tell us to link / feature it.

### Documentation
We should have concise explanations for Tooltips. And use .gif's / screenshots / videos too in a fullpage documentation. And/or sometimes small detail .gif's inside the extension popup? - And (invisible) Tags & alternative names of the features for search (and in different languages).

### Translation
You can help us to [translate](Translations) ImprovedTube. 

### Donate
We are volunteers. ImprovedTube is made with - or out of love for users. Your happiness is the currency of our hearts. We dare to keep ImprovedTube open-source & free, despite it is still a lot of work, that won't stop while YouTube releases updates.

## Test
You can help by [logging](https://github.com/code-charity/youtube/issues/new?assignees=&labels=Bug%2C+Feature+request%2C+good+first+issue%2C+help+wanted%2C+up-for-grabs&projects=&template=bug_report.md&title=) any [bugs](https://github.com/code-charity/youtube/issues?q=is%3Aissue+is%3Aopen+label%3ABug+sort%3Acomments-desc) you find. (As a small team, prioritization is critical, so knowing which issues are impactful for many users or not can help us.) <i> 
- BTW, you can check an extension in incognito mode ( chrome://extensions `details` or  chrome://extensions/?id=bnomihfieiccainjcjblhegjgglakjdd) ) 
- In some cases, we might compare the DOM YouTube gives you, by copying the whole (`<html>` root element; including child elements; in the top left of Dev-Tools: <br> <img src="https://github.com/code-charity/youtube/assets/25022245/ab976601-516a-40ad-970a-a5dbfc490c06" height="90px">  (FireFox:) <img src="https://github.com/code-charity/youtube/assets/25022245/d5c2cd43-b77c-4c65-b9ba-cb6e85a18d9c" align="centered"> <br> There are different versions of this depending on, if you open a new window or clicked a link on YouTube and if you are logged in or not. </i>

# Development  
Welcome! <br> **Some inspiration:** <br> Pinned [issues](https://github.com/code-charity/youtube/issues),  all [labels](https://github.com/code-charity/youtube/labels?sort=count-desc), ([HTMLMediaElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement), etc.);   [**Integration**](https://github.com/code-charity/youtube/pull/2983#issuecomment-2942402379) (Merging of repos; future collaborative structures)  & [**Global ideas**](https://github.com/code-charity/List-of-Ideas/discussions/2)

---

You can view [**Bugs, ordered by activity**](https://github.com/code-for-charity/ImprovedTube-for-YouTube/issues?q=label%3Abug+sort%3Acomments-desc+is%3Aopen+-label%3A_+)  or [label:important](https://github.com/code-for-charity/ImprovedTube-for-YouTube/issues?q=is%3Aopen+label%3Aimportant+sort%3Aupdated-desc). <br> Feature Requests may be ordered by: [#Set-and-forget](https://github.com/code-for-charity/ImprovedTube-for-YouTube/issues?q=is%3Aopen+label%3A%22Set+%26+forget+%28automatic+feature%29%22+sort%3Aupdated-desc), prepared [#Plan](https://github.com/code-for-charity/ImprovedTube-for-YouTube/issues?q=is%3Aopen+label%3A%22%F0%9F%A7%A9Plan+ready%22+sort%3Aupdated-desc), [#Unique](https://github.com/code-for-charity/ImprovedTube-for-YouTube/issues?q=is%3Aopen+label%3A%E2%9C%B0Unique+sort%3Aupdated-desc)ness or [#Should be crowdsourced](https://github.com/code-for-charity/ImprovedTube-for-YouTube/issues?q=is%3Aopen+sort%3Aupdated-desc+label%3A%22Should+be+crowdsourced%22), ...  <br>
We may use [priority lists](https://github.com/orgs/code-charity/projects?query=is%3Aopen) and [difficulty / complexity levels](https://github.com/code-charity/youtube/milestones) (which can be combined in queries). More lists/queries: [readme.md#to-do#labels](https://github.com/code-charity/youtube?tab=readme-ov-file#-%EF%B8%8F-labels--). <br>

## Adding a feature:
- Add a toggle or other UI element in the [menu](https://github.com/code-charity/youtube/tree/master/menu/skeleton-parts). 
  - To add a name edit our [English messages.json](https://github.com/code-charity/youtube/blob/master/_locales/en/messages.json) (and optionally more languages). Please add every (uniquely identifying) synonym you can think of and tags / keywords for search too.
- Find the right spots to call your feature (1. After pageload? During pageload prior to something? And 2. When youtube updates the page (Youtube is a SPA, single page application). Call your feature depending storage (toggle activated) 
   - Name your feature's JS function the same as the toggle, but camelized - so that we may be able to automate calling features (later). <br> Then your function is already also called automatically when set ([1](https://github.com/code-charity/youtube/blob/6cde817714351735d900d6205043a7a0e88ec4b8/js%26css/extension/core.js#L276)). And this passes the value set to the function (mostly the value _true_), in case you will undo something when it is disabled _false_ if this feature. Alternatively we used to do this here [outside feature code](https://github.com/code-charity/youtube/blob/bdc9e0ea6d8113d3514ef22f8657473ae9622032/js%26css/web-accessible/core.js#L168) since most features are set and forget (but spaghetti code is not required for performance). If your feature adds a DOM element, please also name that the same, so that we can potentially remove it automatically (or for multiple Elements start with the feature's name).  In future we may also show animation / introduction when features are (first) enabled _true_.)
- ImprovedTube.storage is a synced copy of chrome.storage, so that your feature can be called from web-accessible scripts too / from the DOM.  
  - We also write all settings as attributes to the <html> element, to allow *CSS-only features*, active before the page loaded. ( <i> This is usually for your convenience. Timing might only mater for the background color. Rare or big CSS may still only be injected depending on JS. (CSS isn't free; Browsers may process CSS rules from right to left.) - In future we should use a rule engine, to allow to set CSS and JS variables alike and crowdsources that (Specifically we should fork and integrate uBlock)

more:
- We have some [global variables & regex](https://github.com/code-charity/youtube/blob/bdc9e0ea6d8113d3514ef22f8657473ae9622032/js%26css/web-accessible/core.js)
- The extension does not work with data much yet: https://github.com/LuanRT/YouTube.js/issues/976 ([...](https://github.com/code-charity/youtube/blob/7212cedadb644f522904b4dcff5cd28a89f35621/js%26css/web-accessible/www.youtube.com/player.js#L1720-L1757) )

- We [observe the DOM](https://github.com/code-charity/youtube/blob/bdc9e0ea6d8113d3514ef22f8657473ae9622032/js%26css/web-accessible/functions.js) for changes to (re-)apply features as soon as certain elements appear.  (If necessary / Troubleshooting)

- We have our extension popup's GUI / re-purposable functions in a little library [Satus.js](https://github.com/code-charity/SATUS) 

- Rare: if your edit **requires** a difference in one browser: Add to our build.py. 

---

Updating the name of a feature or option in our menu? - [Import people's old storage!](https://github.com/code-charity/youtube/wiki/Updating-the-name-or-value-of-a-feature-of-option-in-our-menu%3F-%E2%80%90-Import-people's-old-storage!) 

---

We started labeling some discussions: [Knowledge Base](https://github.com/code-charity/youtube/issues?q=label%3A%22Knowledge%20Base%20%2F%20Documentation%20for%20contributors%22)

---

## Browser Extension Developer convenience (/Efficiency /Methods)
 - **Testing all Browser-Extension changes with 1 click**: [Extension Reloader](https://chrome.google.com/webstore/detail/extensions-reloader/fimgfedafeadlieiabdeeaodndnlbhid) & enable the option to reload the current tab too & set a nice shortcut like `alt`+`E` chrome://extensions/shortcuts <br>
   - (Reload for content-script changes. Others could also be edited in the directory where they are installed)
   - Alternatively fully automatic: https://github.com/rubenspgcavalcante/webpack-extension-reloader 
  
 - [ ] [Build script](https://github.com/code-for-charity/ImprovedTube-for-YouTube/blob/master/py/building%20for%20browser%20stores.md)
   -  + [ ] store APIs / github actions/workflows + auto testing [#842](https://github.com/code-for-charity/ImprovedTube-for-YouTube/issues/842)
 
- Depending what feature you work on : https://github.com/kdzwinel/DOMListenerExtension,  https://chrome.google.com/webstore/detail/visual-css-editor/cibffnhhlfippmhdmdkcfecncoaegdkh, https://chrome.google.com/webstore/detail/editthiscookie/fngmhnnpilhplaeedifhccceomclgfbg

---

<h4> Debate:"Youtube is changing too much" </h4>

- You might get different [Youtube experiments](https://github.com/code-charity/youtube/issues/2251), depending if you are logged in or not.
- (General remedy: We always have the option to sensitively offer GUI on top of Youtube, instead of fiddling to integrate our's:   CSS position:fixed or sticky)

<h4> Debate: "Predicting Youtube-DOM changes?"</h4>   

The important CSS IDs (& pathes) _should_ stay the same in all current & future YouTube.  <br> Yet, we _could_ predict how Youtube might be renaming some still... We can even search for new names when old ones disappear. JS regEx are efficient! 
Optionally extensions can apply to include files with changing names/rules in the repo or so, without requiring to have a new version approved. So we could use any language and react instantly server side.  ( CSS can't do regEx, besides *= ^= $= )

  -  #### Amounts of www.youtube.com variables' names' over time  <br> 1. "view-source:" 2. DevTools (logged-in)

 year  |  1. `yt-`  | 1. `ytd-` | 2. `yt-`  | 2. `ytd-` 
--- | --- | --- | --- | ---  
July 2025 |  31   |  62   |   9729  (10278)  | 4135 (4294) 
May 2024 |  32   |  62   |  2387 (2468) | 3115 (3175) 
2024 |  32  |  63 |  |   
2021|   31 |    61 |  |   
2020 |  24 |  58 |  |   
2018 & 2019   |    700 | 0  |  |   
 2014       |      1400 |   0    |  |    
2013      |   1  | 0  |  |   

 - <b> An editor to compare 3 Versions: </b> [Download](https://web.archive.org/web/20181221013311/http://coodesoft.com/)  ([Alternatives@Wikipedia](https://en.wikipedia.org/wiki/Comparison_of_file_comparison_tools#Compare_features))  <br> (Some YouTube versions:  [archive.org/2021/youtube](https://web.archive.org/web/20211110155759id_/https://www.youtube.com/watch?v=jNQXAC9IVRw), [2020](https://web.archive.org/web/20201110155759id_/https://www.youtube.com/watch?v=jNQXAC9IVRw), [2019](https://web.archive.org/web/20191110155759id_/https://www.youtube.com/watch?v=jNQXAC9IVRw)) <br> <img width="550" src="https://camo.githubusercontent.com/c080b592e64dd16196cee0a1e22f0327678cf5292aa18fa7e5b9c43d2ec76bb0/68747470733a2f2f7765622e617263686976652e6f72672f7765622f3230313731303136303232363238696d5f2f687474703a2f2f636d70702e636f6f6465736f66742e636f6d2f6173736574732f696d616765732f436f6d706172652b2b5f337761795f6d657267652e706e67">

---

### GitHub in general:

- **Pull Requests by command-line:** `gh pr create --base master --title "my PR" --body "fixing..."`   
  - Alternatively:    `hub pull-request` acts as a wrapper for `git`) https://github.com/github/hub
     - (Or if you hate all Pull Requests, we might allow you to make commits after a few PRs)

- **Reading issues in ranked/structured/rewarding way:** We can work on the top bugs, plans & wishes ordered by popularity
   - For example: The bugs on top will be most important and/or half-solved <br> <img src="https://user-images.githubusercontent.com/25022245/192654556-63013b0d-9e44-488c-8176-c3ab44c66e73.png" height="500px">
     - <i> also linked in our readme.md  - "tidy" could be first in the ToDo-List, besides it is last in the ToDo list requiring permission and assumming new contributors reading it, while repeat-contributors tidy already. ) (You might also want to edit our Readme)

