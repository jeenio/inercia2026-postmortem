# Inércia 2026 - A/V breakdown

## Introduction

### Jorge, je bent een eikel

I can't really explain this title. For context, [here is a youtube video](https://www.youtube.com/watch?v=Gy0WO_lbReE) but it's in dutch. Suffice to say, basically it translates to "Jorge, you're a jerk" or something and it's just me being maybe a bit too hard on myself.

The layers of complexity that I self-inflicted in this setup are, in part, my lack of knowledge and just trying to wing it, and also some miscommunication. We didn't know that there were a brand new X32 in the hall. It could have made things **so much easier** but, thanks to one wrong decision, it made things very complicated.

Also, because I had one viable laptopt - and refused to take *yet another* desktop PC - the slides/jingles computer was the same one that was being used for the stream. This really messed up the video routing. Oh well.

### The proven concept

At Impulse 2026, we've managed to run the whole show with a desktop, a laptop, a video mixer and an audio mixer. I really thought we could replicate the simplicity of it at Inércia, and *conceptually* I still think it is possible. The problem is when you have a lot of moving parts and lack of manpower to operate them.

Having the information that, sadly, we wouldn't have no-one controlling the stream, I decided to accumulate streaming and beaming functions, plus audio. That meant keeping it simple, using just one computer and trying to automate as much as possible.

### Lessons learned

To connect it all, we used Bitfocus Companion, a program that you can control in any browser and it allows almost any gear to talk to almost every piece of hardware, using the most common protocols. In this case, I've programmed the control page - that I could access from the tablet and my mobile phone - to mute and mute audio channels, fire up jingles and ambient music, change video outputs in the video mixer, etc.

It *sort of* worked. It was an hassle to control everything and I should have tested it further. Lack of control of which audio was going where, no way to route the camera feed just for the stream, interface not really made for a multi-source live show, those were a few of the problems that I faced and that I need to fix, in case we ever do this again.

## Audio

![audio setup](audio_setup.webp)

When we arrived to the hall, there were some news: a brand new Behringer X32 was there and we couldn't move it. That meant that we needed to setup our control post outside of the régie and, most importantly for this report, the routing was going to be different. In other years, we creatively used a multipar (a series of XLR cables bundled in a single multicord that travels from the stage all the way up to the régie) to connect our mixer to their PA (Public Address, it's the main sound system) and receive sound from the stage. With the X32 that's no longer needed: it connects via a single RJ45 cable to an S32 stage box and it can receive and send all that we need.

"Great!", you might say. Yes, indeed. But I had to make a decision: either I would try to keep the exisiting configuration, routing and setup that I had with all our gear, or start fresh, knowing that the latter would be better but probably take more time. Sadly, I chose the former. The extra layer of complexity messed with my brain and now I had to take care of bus sends, group mutes, everything that it was already programmed had to accommodate the new hardware.

This means that I would have to control both our mixer, the XR18, and the X32, and that meant switching apps in my phone or tablet. I ended up using both of them, plus another control software on the streaming PC. It was totally unnecessary, if only I knew better...

Because the X32 was being used to capture the stage (DJ, mics, etc) I couldn't use just for routing, and the same goes for the XR18. In the end, it was just a big mess and I didn't have the clarity of judgement to restart routing everything.

Adding to that ordeal, I'm *kind of* new to Linux, and running the whole thing from a Linux laptop is a challenge. But it lasted the whole event without crashing and acting weird, so karma points for it.

This whole thing needs an overhaul, but we don't have so much money - and we need more people in the event/stream/beam teams.

## Video

![video setup](video_setup.webp)

Having to accumulate beam and stream duties, and having experimented with it during Impulse, I thought I could pull it off by using just the Osee Gostream Deck. We wouldn't have more than 4 inputs, and 2 outputs should be enough. All good, except the PC with OBS receiving the signal would also be sending stuff to mixer, creating an unwanted feedback, which is what you saw on the stream and in the big screen. Yeah, in both of them! Having just one mixer and one computer, whatever was going to the big screen was also going to the stream, minus some few elements like the party logo, a clock and some other stuff.

Again, not enough testing was made, and having to control it all was, in hindsight, a bit too much. I thought I could do it, like in Impulse, but it was just too many things, especially with the audio part, so the video suffered as well.

We have enough material by now - it wouldn't hurt to have a true 4x4 or 8x8 HDMI mixer - and we should be able to pull this off. We just need more people and time and training.

## What could be changed

- More people controlling. One for the audio, another for the beam and another for the stream. There might be times when there's not really much to do except to just sit and wait, but to be able to monitor, control and pass information for each department is much better and easier than to having to do everything by yourself.

- Less audio mixers. If we have the X32 for next year, I'll build the whole concept around it. Like that, there will be just **ONE** console with a separate mix for the stream, and **that's it**!

- More video mixers. Even though we found out that our Atem Mini has some sort of delay, we need to use it for the stream - and then further test it so that we can use the proper audio delay in OBS to match the image. Sometimes, it's nice to have different things in the bigscreen and in the stream - like a speaker showing slides on stage, we don't need to see him projected behind him, but the stream might need it or even PiP (picture in picture).

- More testing. Either we build a "fake" demoparty some weeks before, just to test the whole equipment, or the A/V teams need to tweak stuff for a day, maximum, to make sure everything is running smoothly. It's hard when we still need to build-up the rest of the event, pick-up stuff, and sometimes eat and sleep, but I guess I was too confident after Impulse that things were already in cruise control.