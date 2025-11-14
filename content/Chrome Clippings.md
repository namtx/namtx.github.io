> This MR will be released by a Feature Flag directly associated with this MR's JIRA ID.,

Clipped from [[CA-1252] Internal API for third party service opt-out checking (!27487) · Merge requests · Personio  personio · GitLab](https://gitlab.personio-internal.de/personio/personio/-/merge_requests/27487) at 2023-10-11.


> This is a test clipping from the Obsidian Clipper,

Clipped from [Obsidian Clipper](chrome-extension://ifcgdbnjliebcfnoicgcchjbhihgbngj/options.html) at 2023-10-11.
> As the error message says, you're using an event page and thus must provide an id to chrome.contextMenus.create to use it in the onClicked listener:

chrome.contextMenus.create({
    id: "some-command",
    title: "some title",
    contexts: ["all"]
});

chrome.contextMenus.onClicked.addListener(function(info, tab) {
    if (info.menuItemId == "some-command") {
        console.log("yay!");
    }
});
This is because the event pages are unloaded after a few seconds of inactivity, so inline callbacks can't be used. Whereas onClicked listener is tracked by Chrome so that the event page is autoloaded when needed.,

Clipped from [javascript - google Chrome extension, add the tab to context menu - Stack Overflow](https://stackoverflow.com/questions/32718645/google-chrome-extension-add-the-tab-to-context-menu/32719354#32719354) at 2023-10-11.