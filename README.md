# rancid-arubaossw

# What This Is

A module for rancid (https://www.shrubbery.net/rancid/) to add support to rancid for HPE Aruba Networking devices running ArubaOS-Switch (AOS-Switch), formerly ProvisionOS (Procurve)

# What This Is Not

This module will *not* provide support for the following:

- Aruba wireless controllers/mobility switches running ArubaOS/AOS - try https://github.com/miken32/rancid-aruba
- Aruba switches running ArubaOSCX/AOS-CX - try https://github.com/jrbinks/rancid-arubaoscx
- HPE Comware devices (a rancid module I've written called cmw will help here, but I need to properly publish it.  You may find old versions floating around, good luck with those ...)

While this module may work on older Procurve-derived devices, and indeed was
devised from the original hlogin and hrancid, it is focused on modern day
devices and testing of any historic 'classic' devices in the Procurve line
is limited-to-nonexistant.

## Installation Requirements

rancid 3.x

## Installation Instructions

If you want to build these, you will need to copy the `*.in` files into the rancid source and adjust Makefiles to include them in the build - sorry.

Otherwise, also included are the built versions,
but paths etc inside them may need adjusting for your environment.

You also need a built hpuifilter binary.

For the built versions:

- Copy `arubaosswlogin.pm` into your rancid bin directory (ie, `/usr/local/rancid/bin` or similar).
- Copy `arubaossw.pm` into your rancid lib directory (ie, `/usr/local/rancid/lib/rancid` or similar).

Add lines to `rancid.types.conf`:

```
arubaossw;script;rancid -t arubaossw
arubaossw;login;arubaosswlogin
arubaossw;module;arubaossw
arubaossw;inloop;arubaossw::inloop
#arubaossw;command;rancid::RunCommand;no page
# system commands
# arubaoscx;command;arubaoscx::CommentOutput;show system
arubaossw;command;arubaossw::CommentOutput;show version
arubaossw;command;arubaossw::CommentOutput;show config files
arubaossw;command;arubaossw::CommentOutput;show flash
# hardware commands
arubaossw;command;arubaossw::CommentOutput;show modules
arubaossw;command;arubaossw::CommentOutput;show tech transceivers
arubaossw;command;arubaossw::CommentOutput;show front-panel-security
# system state commands
arubaossw;command;arubaossw::CommentOutput;show system information
arubaossw;command;arubaossw::CommentOutput;show stack
arubaossw;command;arubaossw::CommentOutput;show config status
arubaossw;command;arubaossw::WriteTerm;write term
```

Add devices to your `router.db`:

```
10.0.0.1;arubaossw;up
```

Add clauses to your `.cloginrc`, something like:

```
add user 10.0.0.1 admin
add password 10.0.0.1 {password}
add method 10.0.0.10 {ssh}
add autoenable 10.0.0.1 1
```

The user you specify will probably need to be in the administrators group on the switch:

TBD

```
conf t
user rancid group administrators
exit
```

## Compatibility

Tested with models from:

- Aruba 2930F
- Aruba 2530 (YA and YB)

It should mostly work for other models running modern ArubaOS-Switch,
and maybe older ones running ProvisionOS.

## Official Status

Not official.  I would like it to be included in the main rancid distribution ...

## Hints

