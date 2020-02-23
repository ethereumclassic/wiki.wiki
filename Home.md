# Welcome to the Ethereum Classic Wiki!   I   _THE WHOLE WIKI HERE IS DRAFT ATM_

>Ethereum Classic wiki covering all things related to Ethereum Classic

This is the community maintained wiki covering all sorts of information on the next-generation peer-to-peer technology platform launched by the Ethereum Foundation, including **Ethereum Classic**, *the generalized blockchain for smart contract development*, as well as sister protocols like [Whisper](https://github.com/ethereum/wiki/wiki/Whisper-pages), *the private low-level datagram communication platform*, and [Swarm](http://swarm-gateways.net/bzz:/theswarm.eth/), *a distributed storage platform and content distribution service*. See [here](https://github.com/ethereum/wiki/wiki/Ethereum-introduction) for an introduction, and other pages in the sidebar.

**Contents**

INSERT TOC HERE WHEN DONE

## Issues and pull requests

If you have a technical issue with a specific client, application or tool, e.g. those listed [here](https://github.com/ethereumclassic/Awesome-ETC), please open an issue in their repository's "ISSUES" category on the GutHub.

While having good documentation is certainly important to help onboard new people, including users and contributors of all kinds, there is a lot to do at the moment in terms of design and implementation, and editing documentation is something that seems best to be done when you are reading or learning about something, using something, building upon something, etc., not usually just for the sake of reading and editing for other users, although reviewing one's own writing is certainly a good practice.

## Contribution guidelines

### Introduction

For a practical introduction to GitHub wikis, see [here](https://help.github.com/articles/about-github-wikis/). See also [the basic strategies to contribute] CONTENT FOLLOWS.

### Fixing vandalism

If you notice that a page is vandalized, such as the footer (which has been frequently vandalized), this home page, or the sidebar, please view the page history (which is the link of a page with a `/_history` appended), and `revert` to the last known good version (which are listed below for convenience for the above pages), by ticking it and the most recent revision, selecting "Compare revisions", and then "Revert changes":

CONTENT FOLLOWS

### Page titles

**Avoid changing the title of a page,** as the link for it will change. In particular, if you change the title for a page, any link to it will just direct to a blank page. (In the case of this page, also the Wiki tab in the header of this repo, as well as any link to the Home page, will just direct to a list of pages.) If you really want to change the title, then create a new page with the new title, move the contents of the old page to the new page, and update the old page with a redirect link to the new page. If you want to translate a page, create a new page and translate the original there. Consider previewing your changes before saving them, and if you detect any errors, fix them. If you happen to get directed to a page, that doesn't exist with a prompt to create a new page, do that, without changing the title. Then check the history of the newly created page. It may be, that there is a history of changes to the page that you just created, with the second most recent change (second to you creating the page) being that someone renamed the page. If so, please fix the page (restore it to the revision before the title was changed or redirect to the new page).

## Wikipedia pillars

Wikipedia has [five pillars](https://en.wikipedia.org/wiki/Wikipedia:Five_pillars), which provide a good standard for contributing to be adapted here. If you have experience with editing on Wikipedia, then that will help with knowing how to edit this wiki, although the contribution rules are less strict. Referencing facts is a key writing and proofreading task, as well as checking, that information is up-to-date (and updating it, if otherwise), correcting grammar, typos, and spelling; and making the wiki comprehensive and easy to understand. Other rules, such as a neutral point of view and no original research are desirable, but may be hard to maintain. Notability is less relevant, this wiki is about all things Ethereum (Classic).

## Translating

The title of the page should start with [Language]: title, e.g. "[German] White Paper" or "[中文] 以太坊Wiki目录". Then add a Table of Contents (ToC) page linking for the language, linking to all pages of that language, and add a link to it in the [footer](https://github.com/ethereumclassic/wiki/wiki/_Footer/_edit).

## License and [contributor license agreement](https://github.com/ethereumclassic/wiki/wiki/CC0-license#list-of-contributors)

Please permit your contributions to be under the [CC0 license](https://creativecommons.org/publicdomain/zero/1.0/legalcode) [[1](https://creativecommons.org/share-your-work/public-domain/cc0/)], which makes your contributions have no rights reserved, putting them in the public domain. This will help to allow for the dissemination of information about Ethereum, the Ethereum Classic ecosystem and Web 3 to the public, in a completely permissive manner. To state, that you accept your contributions to be under a CC0 license, please add yourself to the list of external contributors [here](https://github.com/ethereumclassic/wiki/wiki/CC0-license#list-of-contributors). Otherwise, without adding yourself to the list, your contributions will be all rights reserved. Some previous contributions may have all rights reserved (by contributors that have not agreed to a CC0 license at [pull request 1](https://github.com/ethereumclassic/wiki/pull/1)), since no copyright permission was stated explicitly. Until all previous contributors agree to a CC0 license, and to provide clarity of licensing, you may also wish to add a HTML comment to the top of pages or sections that you contribute to, like so: `<!--*Name Surname*, Github username, **email@domain** and/or other contact methods-->`.

## Editing locally (requires access permission)

Users signed in with GitHub can edit and add pages using a browser or locally. To view the wiki locally, open a terminal (CTRL+ALT+T is a typical keyboard shortcut), run `git clone https://github.com/ethereumclassic/wiki.wiki.git` and then view the files from a file explorer or using `cd wiki.wiki; ls; // Enter a command to open a file from a terminal, e.g. gedit Home.md`.

If you change the headers of the page, it's a good idea to update the contents to reflect that change, using doctoc, but you will need to have access permissions to push changes to this repo; you could ask in the [ETC Discord](https://discordapp.com/invite/HW4GckH), channel "#general" for it.

## Setup

Use a package manager to install NPM or go to https://www.npmjs.com/get-npm. Then run:

`npm install -g doctoc`


## Usage

`# Open wiki folder in a terminal or cd to it.
git pull; # run this if you haven't just cloned or there are any upstream changes, or copy anyway just in case
doctoc --title "**Contents**" .; # it may take a while
git add .;
git commit -m "Update contents by running doctoc --title **Contents**";
git push;`

## Getting started

To get the basic concepts of the Ethereum tech stack visit http://ethereumclassic.org. For another introduction targeted for end users, but also for developers and others, see [here](https://github.com/ethereumclassic/wiki/wiki/Ethereum-Introduction). If you want to get a deeper understanding, start by reading the [whitepaper](https://ethereumclassic.org/blog/2016-08-13-declaration-of-independence/) and the [design rationale](https://github.com/ethereum/wiki/wiki/Design-Rationale). For a more formal review, read the [yellow paper](https://ethereum.github.io/yellowpaper/paper.pdf) or the [Jello Paper](https://jellopaper.org/). If you are interested in being a core developer, find a project such as [these ones](https://github.com/ethereum/wiki/wiki/Clients,-tools,-dapp-browsers,-wallets-and-other-projects) that interests you, and start contributing to that (maybe pro-bono initially, until maintainers like you and decide to hire you). If you start your own project, tell the world about it e.g. on [Twitter](https://twitter.com/), [Peepeth](https://peepeth.com/), [Status](https://status.im/), and [Akasha](https://beta.akasha.world/) and see https://gitcoin.co/grants/quickstart. For Ethereum research and protocol architecture, visit https://ethresear.ch as well as https://github.com/ethereum/wiki/wiki/R&D. If you are interested in developing smart contracts you can see [here](https://en.wikipedia.org/wiki/Ethereum#Programming_languages), as well as under [ÐApp Development](https://github.com/ethereum/wiki/wiki/%C3%90App-Development) (which is also in the sidebar).

For getting started guides, see here

* [Step-by-Step Guide: Getting Started with Ethereum Mist Wallet](https://medium.com/@attores/step-by-step-guide-getting-started-with-ethereum-mist-wallet-772a3cc99af4)
* [Create a Hello World Contract in ethereum](https://www.ethereum.org/greeter)
* [How to create a private Ethereum network Comments Feed](https://omarmetwally.wordpress.com/2017/07/25/how-to-create-a-private-ethereum-network/)


## Downloads

See [here](https://github.com/ethereumclassic/Awesome-ETC#ethereum-classic-network-clients).

## Status / Releases / Development timeline / Roadmap

See [here](https://ethereumclassic.org/roadmap).

## Don't get lost

If you have any question, check the FAQs and Glossary.

## See also

* https://github.com/ethereumclassic/Awesome-ETC, a non-exhaustive list related to the Ethereum Classic network.
Ethereum Classic is an open-source, blockchain and smart contract computing platform.