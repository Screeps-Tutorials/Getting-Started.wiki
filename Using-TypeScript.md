## Why TypeScript

TypeScript is a strongly typed language that makes documentation, code security, debugging and error avoidance astronomically better. When [The International](https://github.com/The-International-Screeps-Bot) rewrote its second version using TypeScript instead over the initial JavaScript version, we found our code was structured better, had astronomically less errors, and the errors we did have were never silly little mistakes, allowing us to focus our energy on actually programming the bot. 

The [Screeps TypeScript Starter](https://github.com/screepers/screeps-typescript-starter) Also comes with a ton of awesome tools that make project management a trillion times easier. With rollup you can specify where you want your code sent to - to MMO, a private server, or a community one - all with one simple command. Additionally, your code project folder can be anywhere on your computer, making version control with git safer (sometimes the Screeps bot code folders reset, get corrupted, etc. when editing) and much easier. 

There's also a great community in the typescript channel in the [Screeps Discord](https://discord.gg/screeps) to help you out if you get stuck, and there are [tons of open source bots made with TypeScript](). Developing with TypeScript is truly empowering.

## Setup

First you should choose a starter it. It's recommended you try forking / cloning either [The International's](https://github.com/The-International-Screeps-Bot/screeps-starter) or [screeper's](https://github.com/screepers/screeps-typescript-starter). Both have pretty comprehensive setup guides that should help you have everything setup for development.

From here, you can start programming your own bot. You should probably overwrite the template bot provided in the src folder, though make sure you utilize the ErrorMapper to conveniently source error stacks for debugging.

Next, visit [Using Git](https://github.com/Screeps-Tutorials/Getting-Started/wiki/Using-Git) to setup your bot's repository