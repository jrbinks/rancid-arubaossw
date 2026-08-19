# rancid-arubaossw

# What This Is

A module for rancid (https://www.shrubbery.net/rancid/) to add support to rancid for HPE Aruba Networking devices running ArubaOS-Switch (AOS-Switch), formerly ProvisionOS (Procurve)

# What This Is Not

This module will *not* provide support for the following:

- Aruba wireless controllers/mobility switches running ArubaOS/AOS - try https://github.com/miken32/rancid-aruba
- Aruba switches running ArubaOSCX/AOS-CX - try https://github.com/jrbinks/rancid-arubaoscx
- Modern Aruba switches (e.g, 2930F) running ArubaOS-Switch/AOS-S - this is the new branding for ProvisionOS, and *should* be supported natively in rancid via device type 'hp' (running hlogin/hrancid) but changes may be required [to be tested]
- HPE Comware devices (a rancid module I've written called cmw will help here, but I need to properly publish it.  You may find old versions floating around, good luck with those ...)

While this module may work on older Procurve-derived devices, and indeed was
devised from the original hlogin and hrancid, it is focused on modern day
devices and testing of any historic 'classic' devices in the Procurve line
is limited-to-nonexistant.

## Installation Requirements

rancid 3.x

## Installation Instructions

If you want to build these, you will need to copy into the rancid source and adjust Makefiles to include them in the build - sorry.

Otherwise, also included are the built versions,
but paths etc inside them may need adjusting for your environment.

You also need a built hpuifilter binary.

For the built versions:

- Copy `arubaosswlogin.pm` into your rancid bin directory (ie, `/usr/local/rancid/bin` or similar).
- Copy `arubaossw.pm` into your rancid lib directory (ie, `/usr/local/rancid/lib/rancid` or similar).

Add lines to `rancid.types.conf`:

```
TBD
```

Add devices to your `router.db`:

```
10.0.0.1;arubaossw;up
```

Add clauses to your `.cloginrc`, something like:

```
add password 10.0.0.1 {PLACEHOLDER-NOTUSED}
add identity 10.0.0.1 {~/ssh/id_rancid}
add user 10.0.0.1 rancid
add method 10.0.0.1 ssh
add noenable 10.0.0.1 1
add cyphertype 10.0.0.1 {aes128-ctr}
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

- TBD:
- Aruba TBD 6300 series (e.g. JL658A 6300M)

It should mostly work for other models running modern ArubaOS-Switch,
and maybe older ones running ProvisionOS.

Tested with ArubaOS-CX versions:

- TBD

## Official Status

Not official.  I would like it to be included in the main rancid distribution ...

## Hints

