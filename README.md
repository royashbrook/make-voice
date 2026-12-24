# make-voice

so this is one file. you paste it into a chat with any ai model you like, and it helps you make a file that sounds like you.

it asks who you write to. you paste a few things you really wrote. it tells you what it sees, and you fix what it got wrong. at the end you get one voice file. paste that into any chat when you want a draft that sounds like you.

you don't need a terminal or an install, just a chat app. it takes 30 to 45 minutes.

## how to use it

1. copy all of this: https://raw.githubusercontent.com/royashbrook/make-voice/main/make-voice.md
2. paste it into a new chat.
3. answer what it asks.

## or add it as a skill

if your agent loads skills, you can install this instead of pasting it. this repo is the skill folder. so clone it into the place your agent keeps skills. for claude code that is:

```
git clone https://github.com/royashbrook/make-voice ~/.claude/skills/make-voice
```

then ask it to make your voice. it is the same walk-through, with two differences.

1. you can point it at files with your writing. it asks first, and it reads only the files you name.
2. at the end your voice is its own skill, like `sam-voice`. it asks where to put it. it only makes a new folder and never writes over one that is there. if it can't do that safely, it gives you the whole file and the path, and you save it.

## does it work?

so there's a ten minute check, for after you have your voice file.

1. copy all of this: https://raw.githubusercontent.com/royashbrook/make-voice/main/check-voice.md
2. paste it into a new chat.
3. paste your voice file when it asks.

you give it six small things to write. it writes each one with your voice file and without it. you pick the one that sounds like you, and it doesn't tell you which is which until the end. guessing gets about 3 of 6. if you share it, share just the score block, not the chat.

## some things to know

1. it only makes your voice, and it's for adults. if you ask it for someone else's, or you are under 18, it says no and it stops.
2. it only learns from words you wrote. if you paste a thread, other people's replies get cut.
3. if a tool rewrote some of your stuff, that can be its own audience. it doesn't get to teach the core of your voice though.
4. it drafts. it never sends anything for you.
5. the voice file has rules and made-up examples in it. it doesn't keep your samples.
6. so how good is it? in early tests on my own writing, another model usually picked the draft with the voice file. it still wanted edits about half the time. if you don't mind pasting a few of your own messages next to the voice file, that may get closer.

## read this first

so don't paste any of your stuff until it tells you what to leave out. it's things like your passwords, your address, anything about a kid, and anything your job says is private, even if you take your names out. whatever you paste into a chat goes to whoever runs that chat app, and you can't take it back.

and keep your voice file to yourself. anyone who has it can use it to write stuff that sounds like you.

## license

MIT
