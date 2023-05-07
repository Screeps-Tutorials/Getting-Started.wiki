## Why a Private Server?

We don't want to push dysfunctional code to MMO, as it can make our bot less efficient or have it stop working entirely. MMO is also slow, and doesn't always provide us with the scenarios we want to test for. Therefore, we need a place to test our code, and a private server works perfectly for this.

## Customization

Check out this section once your private server is working.

To enhance our testing, there are various things we can change about our private server environment.
- The [steamless-client](https://github.com/laverdet/screeps-steamless-client) to more CPU efficiently view your server from the web, instead of using the steam desktop client
- [Commands](https://wiki.screepspl.us/index.php/Private_Server_Common_Tasks) to modify the game environment, or to fix server issues
- (additional) [Mods](https://github.com/ScreepsMods) to change server behaviour easily, like [mongodb](https://github.com/ScreepsMods/screepsmod-mongo) for better performance, [konami](https://github.com/ScreepsMods/screepsmod-konami) to change game constants, or [market](https://github.com/ScreepsMods/screepsmod-market) to, well, add a market

## Docker Version

The Docker version provides much more control, less bugs, no memory leak and much faster speed than the Steam version. It is strongly suggested to use this instead.

1. Go to https://github.com/Jomik/screeps-server[Jomik's screeps server] and follow the readme instructions for https://github.com/Jomik/screeps-server#installation-recommended[installation], https://github.com/Jomik/screeps-server#usage[usage] and https://github.com/Jomik/screeps-server#customization[customization]
2. When the server is running, open the top-left navigator and select "Change Password". Then enter your desired password. Alternatively, run `setPassword('Username', 'YourDesiredPassword')` in the server command line
3. Open `screeps.json` (from the repo directory) and set up the `pServer` section. If you don't have screeps.json, duplicate example.screeps.json and rename the clone to screeps.json
```JSON
"pServer": {
    "email": "username",
    "password": "password",
    "protocol": "http",
    "hostname": "127.0.0.1",
    "port": 21025,
    "path": "/",
    "branch": "default",
    "uglify": false
}
```
4. You can now run `npm run push-pserver` from the bot repo directory

With your private server utilized for development, we can start looking at [Spawning Into the World]()

## Steam Version (Windows)

Please keep in mind the Steam version is slow, has many bugs, contains a memory leak that will slow the server to a crawl after a few hours, and is hard to customize. It is highly recommended you use the https://github.com/The-International-Screeps-Bot/The-International-Open-Source/wiki/Using-a-private-server/_edit#docker-version[Docker] version instead

1. Start Screeps
2. Click Private Server
3. Click Start
4. Open Server location via CMD (`cd C:\Users\<user>\AppData\Local\Screeps\scripts\screeps.com\server`
5. Run `npm install screepsmod-auth`
6. In the `Screep Server` window, click `CLI` tab
7. Type `setPassword('Username', 'YourDesiredPassword')`
8. Open `screeps.json` (from the repo directory) and set up the `pServer` section. If you don't have screeps.json, duplicate example.screeps.json and rename the clone to screeps.json
```JSON
"pServer": {
    "email": "username",
    "password": "password",
    "protocol": "http",
    "hostname": "127.0.0.1",
    "port": 21025,
    "path": "/",
    "branch": "default",
    "uglify": false
}
```
9. You can now run `npm run push-pserver` from the bot repo directory
10. Done :-)

With your private server utilized for development, we can start looking at [Spawning Into the World]()