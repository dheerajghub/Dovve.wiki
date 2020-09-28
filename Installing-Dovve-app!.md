# Installation
This application is working on Twitter API so you can't able to run this app until you gather your API Keys from the <a href="https://developer.twitter.com/">twitter developer portal</a>! Just Sign In and get your API Keys from the developer portal!

![Loading!](https://imgur.com/Xumy24v.png)

## Steps you need to follow.
1. You need to make some changes to the code! Find a file named `Constants.swift` , `path: Dovve->Utils->Constants.swift` change `CONSUMER_KEY`, `CONSUMER_SECRET` and `BEARER_TOKEN` with your keys! (You will find those keys in your Twitter developer portal).

2. Now you need to change your `consumer_key` in the `info.plist` file as well, `path: Dovve->SupportingFiles->info.plist`

![Loading!](https://imgur.com/dDjMHkP.png)

As you can see in the above image just follow this path `URL types -> item0 -> URL Schemes -> item0` now change the value of item0 to `twitterkit-YOUR_CONSUMER_KEY`

3. Now final step you need to set `callback-URL` in your developer portal. Just go to your project in the portal you will find `Authentication setting` there and change your `CALLBACK-URLS` to `twitterkit-YOUR_CONSUMER_KEY://` don't forget to add `://`at the last. And in `Website URL` just add `https://developer.twitter.com/en/apps/create`.

![Loading!](https://imgur.com/9rSN7cu.png)

### And you're done!

Feel free to raise issues if any i'll solve them and let you know!