---
title: "Running Fibre to My Garage"
date: 2026-12-07
tags:
  - hardware
  - networking
  - homenet
---

I recently decided to replace the network connection between my house and garage with fibre. The existing connection is an approximately 60 metre run of armoured Cat6 which takes a fairly long route around the garden. It has worked perfectly well, but when I had some work done to dig a trench on the driveway I took the opportunity to install a dedicated duct directly between the house and garage.

The plan was simple: run fibre through a new duct, use it as the primary connection and keep the existing Cat6 as a physically separate backup. As is often the case, the simple plan turned out to be the easy part!

## The Conduit

Here's the conduit plan, the straight parts are solid pvc 25mm which attach to
the wall and reach each attic. The corners and dashed lines are flexible conduit
which runs inside the flexible conduit I had laid for me.

```text
House               Garage
  |                   |
  `------ Fibre ------'
```

and here's how that looks, before the fibre was installed:

![House-side conduit running up the exterior wall to the soffit, marked with a red arrow][conduit-house-side]

![Conduit running up the inside garage wall towards the attic, marked with a red arrow][conduit-in-garage]

NB. Flexible white conduit was added after these photos to go through the red conduit underneath
each of the straight 25mm PVC conduit runs.

## The Fibre

I ordered a custom 40 metre pre-terminated Connectix OPAL fibre cable from Cable Monkey. I went with:

* OS2 9/125 single-mode fibre
* 4 cores
* LC/UPC connectors
* Two duplex pairs

Four cores gives me two complete links (transmit/recieve). I only need one, so the second duplex pair can remain unused as a spare.

At both the house and garage the permanent fibre terminates into LC keystones in a patch panel. Short OS2 patch leads then connect the patch panels to SFP modules in my UniFi switches. The house has a UniFi Switch Pro 24 PoE, while the garage has an older UniFi Switch 8 150W. The latter only has 1Gb SFP ports, so I used standard 1000BASE-LX 1310nm single-mode SFP modules. This limits the connection to 1Gb for now, but importantly the OS2 fibre itself doesn't. If I eventually replace the garage switch with something supporting SFP+, I can change the optics and run 10Gb over exactly the same fibre.

## The First Problem

The cable arrived with a factory-fitted pulling sock protecting the pre-terminated LC connectors. Unfortunately, it was enormous. Part of my route goes through 25mm conduit I mentioned earlier (internal dia is roughly 19mm). I contacted Cable Monkey and discovered that the pulling sock was approximately 32mm, while the gland connecting it to the cable was approximately 20mm and deliberately bonded in place. They wouldn't supply a pre-terminated cable without the pulling assembly and, being a custom cable, __it wasn't returnable__. Oh no :(

![Factory pulling sock with the curved protective sleeve attached to the black cable gland][fibre-pulling-sock]

![Individual fibre breakouts still passing through the original black gland][fibre-in-original-gland]

I now owned &euro;164 worth of custom fibre that wouldn't fit through the route I'd installed for it. There was only one sensible option. Well, perhaps not sensible. I had to cut the factory pulling assembly off. This involved cutting away the gland and carefully removing some of the epoxy around it without damaging the fibre underneath:

![Fibre cable held in a yellow bench vice while the factory assembly is removed][fibre-cable-in-vice]

Eventually I exposed the four individual fibre breakouts and their LC connectors. The main cable jacket picked up a few marks in the process, but thankfully nothing appeared to penetrate it. I now needed some way of getting four relatively delicate LC connectors through the conduit without destroying them.

![Exposed fibre breakouts and blue LC connectors before the cardboard wrap was added][fibres-loose-before-cardboard]

My replacement for the professionally engineered factory pulling assembly consisted of spare cable sheathing from 1.5mm lighting wire, duct tape and part of a toilet roll. The spare sheathing protected the individual fibre tails and connectors, while the cardboard and tape formed a narrow protective head around everything.

![Partially assembled pulling head with the cardboard still visible above the duct tape][start-of-cardboard-tape-around-cable]

![Finished pulling head fully wrapped in silver duct tape][fibre-cable-covered-in-cardboard-and-tape]

Not exactly how I'd recommend terminating a fibre installation in a data centre. It did, however, fit (just about).

## The Pull

With the new pulling head attached I managed to get the cable through the route from the house attic, down through the soffit, through the underground duct and back up into the garage attic. During the pull I noticed one section of the main cable jacket had become slightly distorted where the cable had bent. At this point I was fairly convinced I'd broken at least one fibre internally. I connected the first duplex pair to the patch panels and then connected the SFP modules. UniFi reported a 1GbE link. Success after a lot of sweating !


## Do It Again

After successfully getting the fibre through the entire route, I realised I'd forgotten a coupler that needed to be installed along the route. There wasn't a shortcut. I had to run the fibre backwards again, install the missing part and then run the cable forwards through the conduit for a second time. Given I'd already modified the factory termination, pulled the cable once and found a suspicious looking bend in the jacket, voluntarily pulling it backwards and forwards again wasn't something I particularly enjoyed. Eventually it was back where it belonged. I also made sure this time to leave enough cable in both attics for generous service loops rather than having the cable pulled tight between its termination points.

Now we have a physical connection (Whoo-Hoo!):

![Blue LC keystones with fibre connectors seated in the patch panel][fibre-in-patch-panel]

![UniFi showing STP blocking on port 26, the 1 GbE fibre link][unifi-stp-blocking]

## UniFi Saves Me From Myself

There was one more brief moment of panic. The original Cat6 connection was still connected between the house and garage when I connected the new fibre link. This meant I had accidentally created two Layer 2 paths between the same switches:

```text
          Cat6
House ------------ Garage
  |                   |
  `------ Fibre ------'
```

UniFi promptly detected the network loop and Spanning Tree Protocol blocked one of the links. For a moment I thought something had gone wrong with the fibre before realising the network was doing exactly what it was supposed to do. The old Cat6 will ultimately remain available as a backup rather than being permanently connected alongside the fibre.

## Testing All Four Cores

Getting a link on one duplex pair proved that two of the four fibre cores had survived everything. I still wanted to know whether I'd damaged either of the spare cores. I disconnected the working pair and moved both ends of the connection onto the second duplex pair. UniFi immediately negotiated 1GbE again.

So the final result is:

* 4 fibre cores installed
* 4 fibre cores working
* Both duplex pairs tested successfully
* 1GbE over either pair
* One active duplex pair
* One completely tested spare duplex pair
* Existing Cat6 available as a physically separate backup route

I also noticed while connecting everything that the individual fibres appear crossed at opposite ends of each duplex pair. This is intentional: Ethernet transmit (TX) at one end needs to arrive at receive (RX) at the other. Perhaps not obvious unless you think about it!!

## Finished

All that's left now is tidying the cable in both attics. I'm leaving large, gentle service loops at each end and securing the main cable loosely rather than putting any pressure on the individual fibre breakouts. I'm also being considerably more careful about dust around the LC connectors than I ever expected to be when I started this project. The nice thing about terminating the permanent fibre into patch panels is that once everything is installed and tested, I shouldn't need to handle it again. Any future changes can be made using the replaceable patch leads. Or getting faster SFP modules in future.

The project ultimately achieved exactly what I wanted. I have a direct single-mode fibre backbone between the house and garage, a tested spare pair of fibres, and the old Cat6 follows an entirely different physical route if I ever need it as a backup. More importantly, the custom fibre cable survived having its factory pulling assembly cut off, being wrapped in a toilet roll, pulled through the conduit, pulled back again and then rerun.

Somehow all four fibres still work.

I'm not touching it again :)

## Bill of Materials

- [Connectix OPAL Pre-Terminated Fibre Cable](https://www.cablemonkey.ie/custom-fibre-pre-terms/13027-pre-terminated-fibre-cable.html) — 40m, 4-core, OS2 9/125 single-mode, LC-LC
- [FS LC/UPC Duplex Single-Mode Keystone Adapters](https://www.fs.com/eu-en/products/206437.html)
- [FS LC/UPC to LC/UPC OS2 Duplex Fibre Patch Leads](https://www.fs.com/eu-en/products/40191.html)
- [FS 1000BASE-LX/LH SFP Transceivers](https://www.fs.com/eu-en/products/29849.html) — 1310nm, 10km, duplex LC, DOM (2x)
- [Deta TTE 25mm White Round uPVC Conduit, 3m](https://www.screwfix.ie/p/deta-tte-round-upvc-white-conduit-25mm-x-3m/284vt)
- [Deta TTE 25mm White uPVC Spacer Bar Saddles, 2-pack](https://www.screwfix.ie/p/deta-tte-upvc-spacer-bar-saddles-25mm-white-2-pack/896vt)
- [Deta TTE 25mm White Female Conduit Adaptors, 2-pack](https://www.screwfix.ie/p/deta-tte-female-conduit-adaptors-25mm-white-2-pack/555vt) — used to connect the flexible conduit
- [Flexible Conduit](https://www.amazon.ie/dp/B084GYDT1K)
- [FloPlast SC250 Solvent Cement, 250ml](https://www.screwfix.ie/p/floplast-sc250-solvent-cement-250ml/14295) — used to bond the conduit to the female adaptors
- [Ideal Yellow 77 Wire and Cable Pulling Lubricant, 950ml](https://www.screwfix.ie/p/ideal-yellow-77-wire-cable-pulling-lubricant-950ml/44462) — used to pull the fibre cable through the conduit

[conduit-house-side]: conduit-house-side.webp
[unifi-stp-blocking]: unifi-stp-blocking.webp
[conduit-in-garage]: conduit-in-garage.webp
[fibre-pulling-sock]: fibre-pulling-sock.webp
[fibre-in-original-gland]: fibre-in-original-gland.webp
[fibre-cable-in-vice]: fibre-cable-in-vice.webp
[fibres-loose-before-cardboard]: fibres-loose-before-cardboard.webp
[start-of-cardboard-tape-around-cable]: start-of-cardboard-tape-around-cable.webp
[fibre-cable-covered-in-cardboard-and-tape]: fibre-cable-covered-in-cardboard-and-tape.webp
[fibre-in-patch-panel]: fibre-in-patch-panel.webp
