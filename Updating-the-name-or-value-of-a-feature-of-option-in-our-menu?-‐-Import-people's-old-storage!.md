### migrating an updated setting stored on many computers still, so that they dont need to click the button again:

- find this is in background.js  @  if(installed.reason == 'update'){...)
 
<code> chrome.storage.local.get('**`feature or setting(old name)`**', function (result) {
if (result.**`feature or setting(old name)`** === '**/`value or option`**'){ 
chrome.storage.local.set({**`feature or setting(new name)`**:'**`value or option(new name)`**'}); }});  </code>


_(this can be removed after the next update. Yet can stay extended as computers are fast.)_