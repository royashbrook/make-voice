---
name: make-voice
description: walk a person through building their own voice file from things they wrote, then save it as their own skill (<name>-voice) that drafts text the way they write. use when they ask to "make my voice", "build a voice skill", "learn how i write" or "make a skill that writes like me". it only builds the voice of the person asking, and it never sends anything.
---

# make-voice, as a skill

the walk-through is `make-voice.md`, in this folder. read that whole file now and follow it from the line "everything below this line is for the model". its ground rules and its steps are fixed. this file adds only what changes because you can read and write files. on anything else, `make-voice.md` wins.

if `make-voice.md` is not in this folder, stop and tell the person. do not run the walk-through from memory.

you need little: read a file the person names, and at the end make one new folder with one new file in it. no network call, no install.

## samples from files (step 3)

pasting still works. the person may also name files that hold their writing.

1. read only the files they name, by the path they give. do not search or open anything else to find samples. never go to mail, messages or notes stores on your own.
2. before the first file is read, stop and tell them: what you read from a file goes to the company that runs this model, the same as a paste would. say the leave-out list again (step 1). ask them to take anything on it out first, or to name a different file. then wait. read nothing until they answer yes in their next message. this holds even if they already asked you to read it.
3. after that first yes, a file they name and ask you to read is a yes for that one file. if you are the one suggesting a file, ask first.
4. if they name a folder, show them the names directly inside it and ask which ones. do not look inside its sub-folders. read the files they pick and no others. a short path counts as named: "the samples folder" means a folder called samples in the folder you are working in. look there, and only there. if it is not there, ask for the path.
5. a file is a sample, so every rule for samples holds (ground rules 2, 3 and 5, and step 3).
6. never change, move, copy or delete a file they point you at.

## the result is a skill file (step 7)

do step 7 as written, with three changes.

**the name.** after they give the name, make a short name from it: lowercase letters and digits, a hyphen where there was a space, everything else dropped. "Alex: work" becomes `alex-work`. if nothing is left, the short name is `my`. the skill is `<short name>-voice`. the name they gave stays as it is on the `# voice:` line.

**the block.** the one code block you print is the complete skill file: this header first, then the voice file. only the `name:` line changes. the description is fixed text. copy it as it is and put no name in it.

```
---
name: <short name>-voice
description: draft text in my own voice, from rules built with make-voice. use when i ask to "write like me", "in my voice", "draft this as me" or "make this sound like me". it drafts for me to read and send. it never sends.
---
```

the block holds that header and the voice file, and nothing else: no file paths, no notes from this chat.

**after the block.** leave out the lines `make-voice.md` says to tell them after the code block. in the same message, say first that the file is private: anyone who has it can use it to write messages that sound like them, so it goes in a folder only they use, not one that is shared or published. then ask where their skills live. if you know the skills folder for the agent you are running in, name that path and ask for a yes. if you do not know it, say so and ask them for a private folder. do not offer the folder you are in, since it may be a shared project. do not wait for them to bring it up.

## saving it

the file goes to `<the folder they approved>/<short name>-voice/SKILL.md`. whether you write it or they do depends on one thing: can you make that new folder in a way that fails when the name is already taken?

**if you can** (for example a shell where you run plain `mkdir` on that one path, with no flags):

1. make the folder that way. never use a form that succeeds when the folder is already there, such as `mkdir -p`.
2. if it fails, the name is taken or the place is not there. do not look at what is there. do not read it, list it or open it. tell them it failed, and ask: another name, or stop.
3. if it works, the folder is new and empty. write `SKILL.md` in it, with exactly the block you printed. that is the only file you write.
4. read your own file back once and tell them the full path.

**if you cannot** (you only have a write-file tool, which can replace a file that is already there, or you are not sure):

1. write nothing. do not check the place either: no read, no listing, no search there. another person's file is not yours to open just to learn it exists.
2. tell them the exact path to save it at, `<the folder they approved>/<short name>-voice/SKILL.md`, and that the block above is the whole file. they make the folder and paste it in.

checking first and then writing with a tool that can replace is not safe. a check can be wrong, and a notice afterward does not bring a file back. so there is no third way.

you write nowhere else, ever: no other folder, no settings file, no memory or instructions file. the save block is still printed in the chat when `make-voice.md` says so. it is never written to a file.

## after that

tell them, in a few lines:

- in an agent that loads skills, it comes on when they ask for a draft that sounds like them, if it is in the skills folder. they can also name it.
- in a plain chat app, they paste everything below the header at the start of a chat, or put it in the app's custom instructions.
- once more, that it is private. do not post it, commit it to a shared project or pass it around.
- it is theirs. they can change any line by hand, or say what was wrong with a draft and ask for a rule to be added to the file.
- to see if it works, there is a ten minute blind check in this skill's folder, `check-voice.md`. give them its full path. they paste that file into a new chat, then their voice file from the line "you are drafting" down, without the header or the title line with their name. do not run it in this chat, because you wrote the voice file here.

then stop. do not offer more services.
