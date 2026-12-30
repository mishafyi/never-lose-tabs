# Never Lose Tabs

Save all open tabs as bookmarks in one click, close them, and open them again whenever you like. Windows you closed by mistake, or lost
in a crash, open again too.

It's a browser extension, free for
[Chrome](https://chromewebstore.google.com/detail/oljpbgnmkafhnmkbfgfocnaiigdpnlcb),
[Edge](https://microsoftedge.microsoft.com/addons/detail/oplnackneamedgekkjohodgcpncbmnbh) and
[Firefox](https://addons.mozilla.org/firefox/addon/never-lose-tabs/). This repository holds its manual and
[changelog](CHANGELOG.md), not its source code.

![After a click on the icon: eight tabs are in the bookmarks and close in a moment](images/save.jpg)

## Save all open tabs and close them

1. Add the extension from the [Chrome Web Store](https://chromewebstore.google.com/detail/oljpbgnmkafhnmkbfgfocnaiigdpnlcb),
   [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/oplnackneamedgekkjohodgcpncbmnbh) or
   [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/never-lose-tabs/).
2. Click its icon. The first time, your browser asks for two things: "Read and change your bookmarks" means writing your tabs there,
   "Read your browsing history" (in Firefox "Access browser tabs") means seeing which tabs are open.
3. Every tab of the window becomes a bookmark, in a folder named after the moment. The extension checks that all of them are there,
   gives the browser four seconds to write them down, and only then closes the tabs.

Tab groups keep their names and colors. Pinned tabs stay open, and so do files from your own computer.

- **Only some tabs?** Select them with Ctrl or Command and click the icon. Or right-click a tab: this one, those to its right, or all
  the others.
- **Several windows?** Right-click the icon and choose "Save and close all windows". Each window becomes a list.
- **By keyboard:** Alt+Shift+S saves and closes, Alt+Shift+L shows your lists. On a Mac, Alt is Option.

## Open them again

"Bring back all" opens a list in this window, "In a new window" in one of its own, and a click on a tab opens that one. The list stays
until you delete it.

Search all lists by a word from a title or an address. Give lists names, put them into folders, and drag lists and tabs into the order you
like.

![A search for one word over all lists](images/search.jpg)

## After a crash, or a window closed by mistake

A few seconds after every change, the extension writes down which windows are open. Look under "Closed windows": the last 30 that you
closed or lost are there, and "Open again" brings one back with its tab groups and pinned tabs. They stay on your computer only, and a
switch in Settings turns this off.

![Three windows from before a crash, with a button that opens them again](images/crash.jpg)

## Where your tabs are

In your own bookmarks, under Other Bookmarks. They stay there when you remove the extension, and with your browser's sync turned on, your
other computers have them too.

```text
Other Bookmarks/
└── Never Lose Tabs/
    ├── December 26, 2026 at 3:15 PM/     what one click saved
    │   ├── Sourdough that works, after eleven tries
    │   └── Lisbon in May (pink)/         a tab group
    └── Trips (lists)/                    a folder you made for lists
```

![The browser's own bookmark manager, with a folder for each list](images/bookmarks.jpg)

## Move your tabs over from OneTab

In OneTab open "Export / Import URLs" and copy the text. Here press "Import links", paste it, and each list becomes a bookmark folder. Any
other list of web addresses works too, one on each line. "Copy the links" gives you a list to take elsewhere.

## Questions

### Why does it ask to read my browsing history?

That is the browser's wording for seeing which tabs are open. The extension reads the addresses and titles of your open tabs. It doesn't
read your history or what is on a page.

### Is anything sent to you?

Not your tabs: they become bookmarks in your own browser. There's no account and no server of ours. Anonymous usage counts, such as which
buttons are used, go to Google Analytics and help fix errors. Settings turns them off, and Firefox sends them only after you say yes.
Details are in the [privacy policy](https://never-lose-tabs.myclaudeapp.com/privacy/).

Only if you remove the extension, your browser opens a short form that asks why, and you decide whether to answer. In Chrome and Edge the
form's address says which version and which browser you had.

### What does it cost?

Nothing.

### OneTab lost my tabs. Can I get them back?

Sometimes: [what to try first, and what to leave alone](https://never-lose-tabs.myclaudeapp.com/onetab-lost-tabs/).

## Report a problem

[Open an issue](https://github.com/mishafyi/never-lose-tabs/issues) and say what happened, in which browser, and which version you have:
Settings shows it. Issues are public, so leave out addresses you'd rather keep to yourself. To write privately:
never-lose-tabs@zerogtalent.com.
