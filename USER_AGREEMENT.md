# vOCC User Agreement and Privacy Notice — Version 1.0

**vOCC — Virtual Operations Control Centre** (formerly Flight Sim Dispatch)
Effective 12 December 2026.

This agreement is between you and **Aeronut Aviation** ("we", "us"), the developer of vOCC. It covers the vOCC
program, its vPilot plug-in, the dispatcher voices and the online services vOCC connects to (the "online services",
including the vOCC hub). You agree to it by selecting I ACCEPT when vOCC asks, or by installing or using vOCC. If you
do not agree, choose DECLINE: vOCC closes, and you must not use it.

## 1. For flight simulation only

vOCC is a hobby tool for flight simulators. **Never use it for real-world flying, navigation, flight planning,
dispatch, maintenance or any safety decision.** Its weather, NOTAMs, charts, routes, fuel and performance figures,
alerts and messages may be wrong, late, incomplete or invented for the simulation. The dispatchers are fictional and
their voices are computer generated. Nothing vOCC says is a real clearance or release.

## 2. Who may use it

You must be at least 13 years old. If you are under the age of majority where you live, a parent or guardian must
agree to this agreement for you.

## 3. Your licence

We give you a personal, non-exclusive, non-transferable licence to use vOCC for your own non-commercial flight
simulation. vOCC is currently free. Donations are optional and buy no extra features, service or rights.

You may not:

- sell, rent or charge for vOCC or anything that depends on it;
- redistribute or re-host the installer (link to the official download page instead);
- modify, decompile or reverse engineer vOCC, except where the law or a component's own licence allows it.

## 4. Test versions and closed beta

vOCC is in testing. It may crash, lose data or behave unexpectedly, and features may change or be removed. Keep your
own copy of anything you cannot afford to lose.

If you were invited to a closed beta, do not share its builds, links or test material outside the organization that
invited you.

## 5. What vOCC does on your computer and in your simulator

vOCC installs for your Windows user. Depending on the features you use and your settings, it:

- checks for updates, and installs them if you choose (or automatically, if you turn that on);
- installs a plug-in in vPilot, connects vPilot to VATSIM for your flight, and enters commands such as radio
  frequencies in vPilot;
- can turn off vPilot's chat sounds, if you agree, and restores them when vOCC is uninstalled;
- files or cancels your VATSIM flight plan when you ask it to;
- can change your simulator aircraft's fuel load, adding or removing fuel at the gate;
- requests services from GSX, answers some GSX prompts, and sets one GSX variable to open GSX's menu;
- sends messages over Hoppie ACARS/CPDLC and actions to SayIntentions.AI when you use them;
- can serve an ACARS screen to a phone or tablet on your home network, if you turn that on.

**You are responsible for what happens on your accounts and on online networks.** vOCC acts on your behalf when it
files, connects, tunes or sends messages. Check automatic actions and be ready to take over.

## 6. Other companies' products and data

vOCC works with, and gets data from, products and services run by others, including Microsoft Flight Simulator,
SimBrief/Navigraph, VATSIM and vPilot, Hoppie, SayIntentions.AI, GSX, and weather, map, chart and airspace
providers. Their own terms and rules apply to your use of them, including VATSIM's Code of Conduct and Code of
Regulations. We do not control them and they may change or stop at any time.

vOCC is not affiliated with or endorsed by any of them, or by any airline, aircraft manufacturer or government
agency. Airline names, callsigns, liveries and product names belong to their owners and are used only to identify
them in the simulation.

Data sources, attributions and third-party licences are listed in the `Licenses` folder installed with vOCC. Those
licences apply to the parts they cover. Some data may only be used non-commercially.

## 7. Conduct rules

These apply to everything you do with the online services, or through vOCC on other networks. Breaking a rule in the
first table earns a warning; breaking one in the second can mean a ban straight away.

**Warning first**

| Rule | For example |
|---|---|
| Be respectful to controllers, other pilots and us | Abusive or hateful messages, harassment |
| No false or spam data | Fake pilot reports, false weather or delay reports, flooding requests |
| Don't misuse vOCC on networks | Using automatic filing or connecting to break network rules, filing junk plans |
| No impersonation | Posing as a VATSIM controller, a dispatcher or the developer |
| Keep a closed beta closed | Sharing builds, links or test material outside your organization |

**Straight to ban**

| Rule | For example |
|---|---|
| Don't attack the service | Breaking into the hub, bulk copying its data, overloading it on purpose, forging or sharing access tokens, getting around limits, using it from anything but vOCC |
| No illegal, sexual or extremist content | Sending it in messages, reports or remarks |
| No ban evasion | Using a new install, account or connection to get round a ban |
| No real-world operational use | Using vOCC to plan or dispatch a real flight |

An honest mistake is not a violation: a wrong pilot report filed in good faith, or a feature misbehaving, gets at
most a note.

## 8. Warnings, bans and appeals

**Warnings and bans.** A first violation earns one written warning. Another violation within 12 months, or one in the
"straight to ban" table, results in a ban. A warning lapses after 12 months without another violation. A person
decides every warning and ban, and records the rule, the evidence and the date.

**What a ban does.** It blocks your install, and where needed your IP address, from the online services. It does not
remove vOCC or your saved data from your computer.

**How we tell you.** We give the reason in writing through the vOCC Discord server where we can reach you.
We often have no way to contact you, so a ban may take effect first; ask us and we will give you the reason.

**Appeals.** You may appeal each ban once, within 30 days, on the vOCC Discord server. Say what happened and include anything that helps us find your install. Where possible, someone other than
the person who issued the ban reviews it. We aim to reply within 14 days. The ban may be upheld, reduced to a
warning, or removed. It stays in place while we review it. Ban evasion cannot be appealed.

We may act at once, without a warning, where needed to protect the service, other people or our legal position.

## 9. Privacy

### Kept on your computer

Your settings, flights, fleet, logbooks and messages are stored in `%LOCALAPPDATA%\FSD`. Uninstalling vOCC does not
delete this folder; delete it yourself if you want it gone.

### Sent to the vOCC hub automatically

vOCC has no user account and does not ask for your name or e-mail address. Each installation gets a random ID. The
hub (hosted on Cloudflare) receives:

| What | Why | How long |
|---|---|---|
| Install ID, IP address, country, vOCC version, time and type of each request | Running the service, fair limits, preventing abuse and enforcing this agreement | Request records and IP addresses: 30 days. Daily totals: up to 400 days (90 days per install). The install ID, version and country are kept longer |
| Airport codes, areas or positions needed to answer a data request | Weather, maps, NOTAMs and other data | As part of the request records |
| While a flight is loaded: callsign, route, flight phase and altitude, about every 2 minutes | Lets us see who is flying what and run the service | Callsign and route are erased after 30 days without use |

This information is **linked to your installation and IP address**, so it is not fully anonymous. If your callsign
or route could identify you, choose them with that in mind.

When you accept this agreement, the hub also records the terms version, the time and the vOCC version against your
install ID. That record is kept while the agreement applies to you, or until you ask us to delete it.

### Shared with other pilots (on by default, can be turned off)

Ride, icing and delay reports (rounded position, altitude, airport, time, weight class, whether on VATSIM) are passed
to other vOCC pilots without your name or install ID. They expire within hours and are deleted within 24 hours.

### Sent only if you agree

**Flight logs.** After a flight, vOCC can send us that flight's system log and any remarks you type. Keys, passwords,
e-mail addresses, your Windows user name and your VATSIM and SimBrief IDs are removed from the log first. Do not put
personal information in remarks. Logs are kept for 30 days. You can change your choice in Settings.

### Warnings, bans and appeals

A ban records the install ID or IP address, the reason, who decided and when. It is kept while the ban lasts, and the
log of ban actions for up to 400 days. Warnings are kept for 12 months. What you send us in an appeal, including your
Discord name, is used only to handle it and is kept for up to 400 days.

### Sent to other services

- vOCC fetches some data directly from providers, who see your IP address and the request.
- SimBrief receives your pilot ID; VATSIM receives your flight plan; you sign in to VATSIM on VATSIM's own page.
- Hoppie receives your logon code, callsign and messages.
- SayIntentions.AI receives your SayIntentions key and the actions you use. These pass through the vOCC hub, which
  does not store them.

Their own privacy policies apply. We do not sell your information or use it for advertising. We may disclose it if
the law requires it.

### Your choices

You can ask us what the hub holds about your install, or ask us to delete it, on the vOCC Discord server. We may keep
what we need to enforce an active ban. You can stop all collection by no longer using vOCC.

## 10. The online services

We may limit, change, suspend or end the vOCC hub or any feature at any time.

## 11. No warranty

vOCC and the online services are provided **"as is" and "as available"**, without warranties of any kind, express or
implied, including fitness for a particular purpose, accuracy, and non-infringement, as far as the law allows.

## 12. Limit of liability

As far as the law allows, we are not liable for indirect, incidental, special or consequential damages, or for lost
data, lost flight records, simulator or add-on problems, or action taken against your account by an online network.
Our total liability for everything to do with vOCC is limited to the greater of what you paid us for vOCC in the past
12 months (donations excluded) or US$20. Nothing here limits liability or rights that the law does not allow to be
limited.

## 13. Ending

You can end this agreement at any time by uninstalling vOCC. It also ends if you seriously break it, and you must
then stop using the online services. Sections 6, 9, 11, 12 and 14 continue to apply.

## 14. General

The law of the place where Aeronut Aviation is based governs this agreement, without affecting consumer rights you have where you live.
If part of it cannot be enforced, the rest still applies.

We may update this agreement. If a change matters, we raise the version number and vOCC asks you to agree to the new
version. Fixes that change no meaning keep the same number.

**Contact:** Aeronut Aviation, through the vOCC Discord server: https://discord.gg/dDFP9Acep6
