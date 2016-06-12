## Setup
* Clone project to your server
* Create "dl" folder with read & write permissions
* (Optional) Create "cache" folder with read & write permissions
* Change your app url in js/app.js (in config)
* Get your token ([instructions below](https://github.com/alashow/music/wiki/home#how-to-get-your-own-token))
* Update your token in app.js and in php files.
* Minify app.js to app.min.js or just change link to js in index.html (you can minify js here http://refresh-sf.com)

You can config apo in helper.php and in app.js (config object).

## Pretty url mode
Pretty url mode converts [long links with long numbers](https://datmusic.xyz/download.php?audio_id=16051160_137323200) links to ["pretty" links](https://datmusic.xyz/JjGBD:AEnvc). [converter gist](https://gist.github.com/alashow/07d9ef9c02ee697ab47d)

Rewrite example for nginx:
```
location / {
  rewrite "^/(-?\w{0,20}:\w{0,20})$" /download.php?id=$1 last;
  rewrite "^/stream/(-?\w{0,20}:\w{0,20})$" /download.php?stream=true&id=$1 last;

  rewrite "^/(-?\w{0,20}:\w{0,20})/(64|128|192|320)$" /download.php?id=$1&bitrate=$2 last;
  rewrite "^/stream/(-?\w{0,20}:\w{0,20})/(64|128|192|320)$" /download.php?stream=true&id=$1&bi
trate=$2 last;
}
```

## How to get your own token
First, To get your own token you need first create VK Application at https://vk.com/editapp?act=create
Then, get your APP_ID and CLIENT_SECRET at application settings.
Lasly, open this url from your logined to VK browser. Allow permissions, then it will redirect you to blank.html with your token as get parameters:
https://oauth.vk.com/authorize?client_id=YOUR_APP_ID&client_secret=YOUR_CLIENT_SECRET&scope=audio,offline&response_type=token