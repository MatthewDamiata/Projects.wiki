# Bonfire

## The Problem
My friends and I use Discord almost every night. Whenever we're waiting in queue for a game or just sitting around we like to play word games or pose hypotheticals to each other. However, it's not always easy to come up with these things or to start these games if you're talking to new people. We thought it would be a fun idea to make a bot to start that process for you -- a bot that would provide prompts and games so groups of people could be entertained and form friendships with each other.

## Methods
To program the bot, we used Python and the Discord.py API. Setting it up was very straight forward, as Discord.py has thorough documentation. We coded a few commands, #wyr (Would You Rather), #nhie (Never Have I Ever), and some quick ones like #joke, #trivia, etc. This worked for a few prompts, but we needed a database to store hundreds of different prompts so that people could use the bot frequently and not see the same ones twice. We chose MongoDB for this as it allows for the more flexible NoSQL structure. The basic idea is that we would have individual prompts in the database and then randomly match them in the code. For example, there may be a prompt that says "Would You Rather your feet fit into any pair of shoes OR you can summon bananas at will" This question was randomly generated, taking "your feet fit into any pair of shoes" and "you can summon bananas at will" randomly from the DB. We allowed the user to actually choose an option by reacting to a message, and then using Matplotlib we displayed a graph for the percentage of people that chose that option

## The Solution
The outcomes of Bonfire are:
* 9 unique commands that can engage conversation between groups
* Interactive voting system that tracks all time votes for a certain combination (applies to would you rather and never have I ever)
* Graphical display after voting of what percentage of people chose each option
* A website that allows you to click one button and invite Bonfire to any Discord server
* An always online Bot (hosted by Heroku)