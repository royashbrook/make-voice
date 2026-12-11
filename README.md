# make-voice

so this is one file. you paste it into a chat with any ai model you like, and it helps you make a file that sounds like you.

it asks who you write to. you paste a few things you really wrote. it tells you what it sees, and you fix what it got wrong. at the end you get one voice file. paste that into any chat when you want a draft that sounds like you.

you don't need a terminal, an account or an install. it takes 30 to 45 minutes.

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

## some things to know

1. it only makes your voice. if you ask it for someone else's, it says no.
2. it only learns from words you wrote. if you paste a thread, other people's replies get cut.
3. if a tool rewrote some of your stuff, that can be its own audience. it doesn't get to teach the core of your voice though.
4. it drafts. it never sends anything for you.
5. the voice file has rules and made-up examples in it. it doesn't keep your samples.
6. so how good is it? a draft with the voice file sounds a lot more like you than a draft with no help. if you don't mind pasting a few of your own messages next to the voice file, it gets closer still.

## read this first

take out passwords, account numbers and other people's private details. your samples are not in the voice file, but anything you paste into a chat still goes to whoever runs that chat app.

## license

MIT
