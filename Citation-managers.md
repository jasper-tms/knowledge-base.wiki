Despite the fact that literally everyone in science needs to deal with citations, somehow, all citation managers I’ve ever had the displeasure of working with suck in some serious ways. A common struggles is that when working in google docs, there are multiple different types of authentication that can play a role:
- The account that is authenticated for Google Chrome
- The account that is authenticated for Google Docs
- The account that is authenticated in the citation manager
And this level of complexity trips up a lot of citation managers.

As of 2022, I use and recommend [Zotero](#zotero).

### ReadCube Papers
- MS Word plugin works reasonably well. Can’t remember how extensively I’ve used it but I remember that when I’ve needed to do reference management word, I’ve gotten by with the ReadCube Papers plugin. Think I used it for my thesis.
- Google docs plugin straight up doesn’t work (as of 2022).

### Paperpile
- MS Word - haven’t tried it
- Google docs plugin sort of works, but is very picky about which google account is being used for chrome browsing and for google docs. Couldn’t get it to work properly when browsing with jasper.s.phelps@gmail.com but using google docs with jasper.phelps@epfl.ch

### Zotero
- MS Word - haven’t tried it
- Google docs
    - Install the [Zotero](https://www.zotero.org/download/) desktop app
    - Install the [Zotero Connector](https://chrome.google.com/webstore/detail/zotero-connector/ekhagklcjbdpajgpjgmbionohlpdbjgc) google chrome extension. (NB: this is a google chrome extension, not a google docs add-on which is how most other citation managers work.)
    - Now a Zotero tab should appear on any google doc opened by the chrome browsing account where the extension was installed. (The account authenticated in the google docs app can be a different one from the chrome browsing account, so I can be browsing though my standard jasper.s.phelps@gmail.com but authenticated in google docs as jasper.phelps@epfl.ch and there’s no problem.)
    - When you go to add a citation into a google doc by pressing a button in the Zotero dropdown, chrome talks to the Zotero desktop app which must already be open on your computer. Through the desktop app you select which citation you want to add and press enter, then return to your google doc.
        - Zotero needs permission to change your google doc, so you may get a popup saying “Choose an account to continue to Zotero Google Docs Integration”. Choose the account that you’re authenticated in google docs with.
        - Also of importance is that you can be logged into the Zotero desktop app with any account – as long as there’s a library of articles there, it’ll work, regardless of if your Zotero account email address is different from the one you’re using for chrome browsing or gdocs authentication.


## Other citation-related tools
### Journal abbreviations
Each journal has an official abbreviation (e.g. `Nature Communications` -> `Nat. Commun.`) specified by [ISO4](https://www.iso.org/standard/3569.html). The original specification is behind a paywall but you can find each journal's abbreviations on other sites:
- [NCBI's National Library of Medicine catalog](https://www.ncbi.nlm.nih.gov/nlmcatalog/journals) (e.g. [PLoS Biol.](https://www.ncbi.nlm.nih.gov/nlmcatalog/?term=%22PLOS+biology%22))
- [Academic Accelerator](https://academic-accelerator.com) (e.g. [Nat. Commun.](https://academic-accelerator.com/Journal-Abbreviation/Nature-Communications))
- [This WSL page](https://www.wsl.ch/en/publicationssearch/list-of-journal-abbreviations.html) (seems a bit less complete than others though)

### Citation styles
The "Official repository for Citation Style Language (CSL) citation styles" can be found at https://github.com/citation-style-language/styles. You can find citation styles here for basically every journal, e.g. `nature.csl`, `science-without-titles.csl`, `ieee.csl`, etc. These .csl files can be easily imported into citation managers like Zotero to allow you to easily format your inline citations and your bibliographies in the same way as any journal.

The CSL language is not terribly hard to learn the basics of, meaning you can make tweaks to citation styles just by opening the .csl file in a text editor and hacking around until you figure out how to make the tweak you want. Hardcore users can consult the full CSL specification [here](https://docs.citationstyles.org/en/stable/specification.html).