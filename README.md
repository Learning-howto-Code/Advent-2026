# 2026 Hackclub Advent

Hack Club Advent is a set of 10 daily coding challenges leading up to Christmas. Each day I made something, and shipped it!

## Day 1

Day 1's challenge was to make 3 3d printable snow flakes in CAD! To be honest, the only reason I even did this YSWS was because the first day was CAD, and that hooked me :).

![Three snowflake designs in CAD](<https://cdn.hackclub.com/01a2822b-08de-778e-ad09-37ca44ac946f/Screenshot%202026-12-16%20at%208.03.04%E2%80%AFPM.png>)

![The first two snowflakes, 3D printed](https://cdn.hackclub.com/01a2822a-ea99-7c54-ac53-aedc18213ccc/IMG_0499.JPG)

These are 3 designs I made, and the first 2 printed out. I loved this day, and it was super fun to make something ornamaental in CAD.

## Day 2

Day 2's challenge was to make flappy bird in Godot. This was my first time using Godot, or really any game design at all (other than scratch), and it was REALLY HARD. I was really surprised how foriegn the IDE felt compared to VSC or a tui, and I didn't like, but mabe I just need more practice. Here is a picture of my game.

![My Flappy Bird game in Godot](<https://cdn.hackclub.com/01a2822d-78ad-78a7-9517-23b46fd18c9f/Screenshot%202026-12-16%20at%208.05.42%E2%80%AFPM.png>)

# Day 3

Day 3's challenge was to make a PCB NFC card in KiCAD! In the past, I've really hated using KiCAD, but I'm really glad that Advent pushed me to make this, because it was really fun, and I think that I'm starting to get past the learning curve!

### What is it?

The PCB is a little Near Fielf Contact Circuit. Basscialy your phone sends out magentic signals, and this board picks up on them and sends back information, like a link to a webiste. The really cool part is that all of the power comes from the phone itself! I decided to make it fairly small, and designed it to fit on a keychain or something similiar, so you could easily share all of your contact info with somebody. Other than that it's pretty bassic, with a little LED to show it working.

### The design

[cdn.hackclub.com/01a285a8-00f7-7b34-a2d9-215644082628/Screenshot%202026-12-17%20at%2012.18.27%E2%80%AFPM.png](<https://cdn.hackclub.com/01a285a8-00f7-7b34-a2d9-215644082628/Screenshot%202026-12-17%20at%2012.18.27%E2%80%AFPM.png>)

[cdn.hackclub.com/01a285a7-698b-7a43-a5f2-31e281e1d1c7/Screenshot%202026-12-17%20at%2012.17.48%E2%80%AFPM.png](<https://cdn.hackclub.com/01a285a7-698b-7a43-a5f2-31e281e1d1c7/Screenshot%202026-12-17%20at%2012.17.48%E2%80%AFPM.png>)

### BOM



| Designator | Footprint                            | Quantity | Value          | LCSC Part # |
| ---------- | ------------------------------------ | -------- | -------------- | ----------- |
| C1         | 0603                                 | 1        | 220n           |             |
| D1         | 0805                                 | 1        | LED            |             |
| R1         | 0603                                 | 1        | 47             |             |
| U1         | NXP_SOT902-3_XQFN-8_1.6x1.6mm_P0.5mm | 1        | NT3H2111W0FHKH | C710403     |
