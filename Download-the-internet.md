# How to download things off the internet
Specifically, how to use python to download images and videos that web browsers intentionally make hard to download by not providing a `right-click->save-as` button.

On my 2020 MacBook I have a virtualenv named `download-the-internet` that has `youtube-dl` and `instaloader` installed (both using pip)

## youtube-dl : for YouTube and Twitter
* Syntax: youtube-dl [twitter or youtube link including http://]

## instaloader : for Instagram
[Documentation](https://instaloader.github.io/basic-usage.html#basic-usage)

To download media from a single post:
* Syntax: instaloader -- -[instragram post’s hash]
* Example for downloading https://www.instagram.com/p/CJtoL8qhSaj/: instaloader -- -CJtoL8qhSaj

