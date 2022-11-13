Introduction
-----
On this wiki, we want to give you a tutorial about how to host **Shaii** on **Windows** & **Linux** machine.

Disclaimer
-----
We are assuming that you already understand any of these, so if you got any errors then you should know what the current error you just occurred. You should fix the error by yourself. We DON'T provide direct installation support.

Prerequisite (On any machine)
-----
- Runtime Environment (**Required**)
  - [Node.js](https://nodejs.org/en/) (`v16.9.0` or newer)
- Multimedia Library (**Required**)
  - [ffmpeg](https://ffmpeg.org/download.html) (We don't recommend using `ffmpeg-static`)
- Main Node.js Library (**Required**)
  - [discord.js](https://discord.js.org) (`v14.6.0`) `npm install discord.js@14.6.0`
  - [distube](https://distube.js.org) (`v4.0.4`) `npm install distube@4.0.4`
  - [dotenv](https://www.npmjs.com/package/dotenv) `npm install dotenv`
  - [@discordjs/voice](https://www.npmjs.com/package/@discordjs/voice) `npm install @discordjs/voice`
- Opus Encoding Library (**Required**)
  - [@discordjs/opus](https://www.npmjs.com/package/@discordjs/opus) `npm install @discordjs/opus`
- Encryption Packages (Only choose **ONE**)
  - [libsodium-wrappers](https://www.npmjs.com/package/libsodium-wrappers) (Easy to install, but not good as **sodium**) `npm install libsodium-wrappers`
  - [sodium](https://www.npmjs.com/package/sodium) (Hard to install, but it's better than **libsodium-wrappers**) `npm install sodium`
- Dependencies
  - [@distube/yt-dlp](https://www.npmjs.com/package/@distube/yt-dlp) (**Required**) `npm install @distube/yt-dlp`
  - [@distube/spotify](https://www.npmjs.com/package/@distube/spotify) (Optional) `npm install @distube/spotify`
  - [@distube/soundcloud](https://www.npmjs.com/package/@distube/soundcloud) (Optional) `npm install @distube/soundcloud`
  - [bufferutil](https://www.npmjs.com/package/bufferutil) (Optional) `npm install bufferutil`
  - [erlpack](https://github.com/discord/erlpack) (Optional) `npm install discord/erlpack`
  - [utf-8-validate](https://www.npmjs.com/package/utf-8-validate) (Optional) `npm install utf-8-validate`
- Process Management (Optional)
  - If you want to make the bot run 24/7 (non-stop), you can install this dependency by typing `npm install --global pm2` in your console

Installation Steps (Windows)
-----

1. All prerequisites MUST be done at first.
2. Download the `.zip` file from [Releases](https://github.com/hyperion-foundation/shaii/releases/) page. If you want to choose the stable version (production ready), download the file that has `Latest` tag. For the unstable version (non-production ready), download the file that has `Pre-release` tag.
3. After the file got downloaded, then you should extract the `.zip` file.
4. After extracting the file, now, you should edit the `.env` file first (bot token & prefix), and after you edit it, you can do a test run by typing `node index.js` command on your console.
5. To make the bot run 24/7, first, you can type `pm2 start index.js --name "Your Bot Name"` command on your console.

Installation Steps (Linux)
-----

Coming Soon!