---
title: The XMPP Newsletter November 2026
date: 2026-12-07T20:00:00
categories: ['Newsletter']
summary: "In this Newsletter edition: Multiple XMPP Events upcoming, Matthew Wild interview on Prosody and Snikket, almost ten XMPP Client updates and also updates on six XEPs! And you can access a new XMPP Newsletter RSS feed."
---

{{< figure src="/images/newsletter/xmpp_newsletter_banner.jpg" caption="XMPP Newsletter Banner" >}}

Welcome to the XMPP Newsletter, great to have you here again!
This issue covers the month of November 2026.

The [XMPP Newsletter](/categories/newsletter/) is brought to you by the [XSF Communication Team](/about/xsf/comm-team/) and contributors of the XMPP community.

Just like any other product or project by the XSF, the Newsletter is the result of the voluntary work of its [members and contributors](#newsletter-contributors--translations).
If you are happy with the services and software you may be using, please consider saying thanks, donate below or help these projects!

Interested in contributing to the [XSF Communication Team](/about/xsf/comm-team/)?
Read more [at the bottom](#help-to-publish-the-xmpp-newsletter).

## Info: XMPP Newsletter only RSS Feed!

You can access the XMPP Newsletter now through a [dedicated RSS feed](https://xmpp.org/categories/newsletter/index.xml)!

## XMPP Events

{{< event type="Conference" location="Hamburg, Germany" title="XMPP Assembly at 40th Chaos Communication Congress (40C3)" start_date="2026-12-27" end_date="2026-12-30" url="/2026/11/xmpp-assembly-at-the-40th-chaos-communication-congress-40c3/" >}}
{{< event type="Summit" location="Brussels, Belgium" title="XMPP Summit 30" start_date="2027-01-28" end_date="2027-01-29" url="/2026/11/xmpp-summit-30/" >}}
{{< event type="Conference" location="Brussels, Belgium" title="XMPP & Realtime Lounge at FOSDEM 2027 + Decentralised Messaging devroom" start_date="2027-01-30" end_date="2027-01-31" url="https://fosdem.org/2027/">}}
- The [di.day](https://di.day/en) takes place every [first Sunday of the month](https://fosstodon.org/@xmpp/116867255827209479) where the XMPP community also [promotes their solutions](https://di-day.xmpp.link/)! di.day is a mainly German initiative to help people switch to open-source and privacy-friendly solutions.

See also the [XMPP Events page](/community/events/).

## XMPP Videos and Talks

- [Matthew Wild being interviewed on Prosody and Snikket](https://gultsch.video/w/jzCyAMDijjXKaNZEqCSUaG) in a bonus episode of NET⫽SPLIT. Daniel Gultsch is in London for an XMPP Sprint and interviews Matthew Wild, the developer of Prosody, about how he got started with XMPP, the early days of the XMPP Standards Foundation and his latest project 'Snikket'.

{{< figure src="/images/newsletter/2026-12-07/2026-11_podcast_netsplit.png" caption="Matthew Wild in the NET⫽SPLIT interview with Daniel Gultsch." href="https://gultsch.video/w/jzCyAMDijjXKaNZEqCSUaG" >}}

## XMPP Articles

- [London Sprint Review](https://polarian.dev/posts/2026-11-13-lxs-review.html) by [Polarian](https://polarian.dev) who is telling about his experience in co-organising a sprint from his point of view.

## XMPP Software News

### XMPP Clients and Applications

- [Conversations](https://conversations.im/) versions 2.21.1 through 2.21.5 introduced OAuth support, making it the first XMPP client to offer this feature. The updates also make Google push notifications available as an opt-in option in the F-Droid flavour and fix PGP-encrypted file transfers. Additionally, several minor security fixes were applied across these releases, including vulnerabilities uncovered by third-party LLM analysis. ([2.21.1](https://codeberg.org/iNPUTmice/Conversations/releases/tag/2.21.1), [2.21.2](https://codeberg.org/iNPUTmice/Conversations/releases/tag/2.21.2), [2.21.3](https://codeberg.org/iNPUTmice/Conversations/releases/tag/2.21.3), [2.21.4](https://codeberg.org/iNPUTmice/Conversations/releases/tag/2.21.4), [2.21.5](https://codeberg.org/iNPUTmice/Conversations/releases/tag/2.21.5))
- [Fluux Messenger](https://github.com/processone/fluux-messenger/blob/main/README.md), has released versions [0.18.2](https://github.com/processone/fluux-messenger/releases/tag/v0.18.2), [0.18.3](https://github.com/processone/fluux-messenger/releases/tag/v0.18.3) and [0.19.0](https://github.com/processone/fluux-messenger/releases/tag/v0.19.0) of its modern, cross-platform XMPP client for communities and organisations. Please, go straight to the [full changelog](https://github.com/processone/fluux-messenger/blob/main/CHANGELOG.md) for all the details.
- [Gajim](https://gajim.org/) has released version [2.7.0](https://gajim.org/posts/2026-11-03-gajim-2.7.0-released/) of its free and fully featured chat app for XMPP. This release comes with a better macOS integration, simplified message selection, and a large collection of bug fixes and general improvements. Thank you for all your contributions!

{{< figure src="/images/newsletter/2026-12-07/gajim-xmpp-address-completion.png" caption="Gajim adds XMPP address completion" >}}

- [Kaidan](https://www.kaidan.im/) has released version [0.17.0](https://www.kaidan.im/2026/11/05/kaidan-0.17.0/) of its user-friendly and modern chat app for XMPP. This release brings two new XEP implementations: support for reporting spam/abusive senders/messages ([XEP-0377](/extensions/xep-0377.html): Blocking Command Reports) and retracting messages ([XEP-0424](/extensions/xep-0424.html): Message Retraction), among many new features and bug fixes. You can find a detailed list of new features and bugfixes in the [changelog](https://invent.kde.org/network/kaidan/-/blob/master/NEWS.md).
- [Movim](https://mov.im/login) releases [version 0.35.5](https://mov.im/community/pubsub.movim.eu/Movim/movim-0-35-5-more-fixes-and-improvements-VFMKSB) with fixes around message editing, reactions and publication retrieval. In addition, there is a new docker image, JavaScript modernisation and Movim now publishes your avatar on the XMPP network with the open access model.
- [Profanity](https://profanity-im.github.io/) has released versions [0.19.0](https://github.com/profanity-im/profanity/releases/tag/0.19.0) and [0.20.0](https://github.com/profanity-im/profanity/releases/tag/0.20.0) of its console based XMPP client written in C. These releases bring a rather large list of new features, bug fixes, documentation and notes on code refactoring among other interesting tid bits of information. Please make sure to read the [changelog](https://github.com/profanity-im/profanity/blob/master/CHANGELOG) for all the details. The Profanity team also published several more blogposts in a development update 2026 [catch-up series in their blog](https://profanity-im.github.io/blog/post/index.html).
- [Psi+ 1.6.1.54 through 1.6.1.168 installer](https://sourceforge.net/projects/psiplus/files/Windows/Personal-Builds/KukuRuzo/) have been released.
- [Wimsy](https://github.com/dwd/Wimsy/blob/main/README.md), has released version [0.0.6](https://github.com/dwd/Wimsy/releases/tag/v0.0.6) of it cross-platform XMPP client built with Flutter.
- [Cheogram](https://cheogram.com): The [Cheogram Android 2.19.4-fdroid version](https://f-droid.org/en/packages/com.cheogram.android/) has been rebased on a newer upstream and with many bugfixes. The [Cheogram Webclient](https://app.cheogram.com) is now in Beta after three years! Web version requires websocket support on the server, Tauri build works with standard XMPP. Snikket compatible servers are recommended here in general. Releases and Tauri builds available for free during the [beta listed as "demo"](https://mboa-dev.itch.io/cheogram).

{{< figure src="/images/newsletter/2026-12-07/cheogram_WWW.png" caption="Cheogram Webclient impressions" >}}

Find more [XMPP Clients](/software/?category=clients).

### XMPP Servers

- [Lonewolf 0.3.0](https://github.com/lonewolf-im/lonewolf/releases/tag/v0.3.0) has been released. This release now supports federation and direct TLS.
- [MongooseIM](https://www.erlang-solutions.com/technologies/mongooseim/) has released versions [6.11.0](https://github.com/esl/MongooseIM/releases/tag/6.11.0) of their enterprise instant messaging solution. You can read all the details in the [changelog](https://github.com/esl/MongooseIM/blob/master/CHANGELOG.md).
- [Prosody IM](https://prosody.im/) is pleased to announce version [13.0.8](https://blog.prosody.im/prosody-13.0.8-released/), a new minor release from the stable branch. This is an important security release for the Prosody 13.0 series. It fixes a wide range of issues that have been reported in recent weeks. It is strongly recommend that all Prosody operators upgrade to Prosody 13.0.8 as soon as possible. Make sure to read the [changelog](https://prosody.im/doc/release/13.0.8) for all the details. For full details of the security issues, please see the [separate advisory](https://prosody.im/security/advisory_2026_8112eaa9/).

Find more [XMPP Servers](/software/?category=servers).

### XMPP Libraries & Tools

- [peertube-plugin-livechat](https://github.com/JohnXLivingston/peertube-plugin-livechat/blob/main/README.md), a plug-in meant to provide a chat system for [Peertube](https://joinpeertube.org/) videos, versions [15.0.0](https://github.com/JohnXLivingston/peertube-plugin-livechat/releases/tag/v15.0.0) has been released. You can read all the details in the [changelog](https://github.com/JohnXLivingston/peertube-plugin-livechat/blob/main/CHANGELOG.md).
- [python-nbxmpp](https://dev.gajim.org/gajim/python-nbxmpp/-/blob/master/README.md), a Python library that provides a way for Python applications to use the XMPP network, version [7.5.0](https://gitlab.com/gajim/python-nbxmpp/-/releases/7.5.0) has been released. Full details on the [changelog](https://dev.gajim.org/gajim/python-nbxmpp/-/blob/master/ChangeLog?ref_type=heads).
- [QXmpp](https://invent.kde.org/libraries/qxmpp/-/blob/master/README.md), the cross-platform C++ XMPP client and server library, versions [1.17.1](https://invent.kde.org/libraries/qxmpp/-/tags/v1.17.1) and [1.17.2](https://invent.kde.org/libraries/qxmpp/-/tags/v1.17.2) have been released. Full details on the [changelog](https://invent.kde.org/libraries/qxmpp/-/blob/master/CHANGELOG.md).
- [slixmpp 1.18.0](https://blog.mathieui.net/en/slixmpp-1-18.html) has been released.
- [strophejs](https://github.com/strophe/strophejs/blob/master/README.md), a JavaScript library for speaking XMPP via BOSH ([XEP-0124](/extensions/xep-0124.html) and [XEP-0206](/extensions/xep-0206.html)) and [WebSockets](/rfcs/#7395), version [6.0.0](https://github.com/strophe/strophejs/releases/tag/v6.0.0) has been released. The release comes with many fixes and notices on breaking changes. You can read the full [changelog](https://github.com/strophe/strophejs/blob/master/CHANGELOG.md) for all the details.
- [xmpp-rs](https://gitlab.com/xmpp-rs/xmpp-rs/-/blob/main/README.md) has released [jid-0.12.4](https://gitlab.com/xmpp-rs/xmpp-rs/-/tags/jid-0.12.4), an updated version of their Jabber ID parsing library.
- [Borogove](https://borogove.dev), the SDK that makes it easy to build your own custom chat experience on top of any Snikket-compatible server, has released alpha 2 released.

Find more [XMPP Libraries & Tools](/software/?category=libraries).

---

## XMPP Standards Foundation (XSF) Announcements

#### XMPP Summit 30

The XMPP Standards Foundation (XSF) is excited to announce the [30th XMPP Summit](https://xmpp.org/2026/11/xmpp-summit-30/) taking place in Brussels, Belgium next year - just before FOSDEM 2027.
The XSF invites everyone interested in development of the XMPP protocol to attend, and discuss all things XMPP - both in person and remotely!

{{< figure src="/images/promo/xmpp_summit_30_source.svg" alt="The XMPP Summit 30 banner with the XMPP Logo and the date 28-29 Jan '27." >}}

### XMPP Software comparison

The [XMPP Software comparison](https://xmpp.org/software/software-comparison/) has been extend by two features: XMPP Compliance Suite status as well as direct link to each selected software if you click on its title.
Find the XMPP software that suits you best!
Many thanks to the contributors Asish and [cal0pteryx](https://liberapay.com/cal0pteryx/).

{{< figure src="/images/newsletter/2026-12-07/2026-12_software_comparision.png" caption="The XMPP Software Comparison showing now the Compliance Suite status" >}}

---

## Extensions and specifications

The XMPP Standards Foundation develops extensions to XMPP in its [XEP series](/extensions/) in addition to [XMPP RFCs](/rfcs/).
Developers and other standards experts from around the world collaborate on these extensions, developing new specifications for emerging practices, and refining existing ways of doing things.
Proposed by anybody, the particularly successful ones end up as Final or Active - depending on their type - while others are carefully archived as Deferred.
This life cycle is described in [XEP-0001](/extensions/xep-0001.html), which contains the formal and canonical definitions for the types, states, and processes.
[Read more about the standards process](/about/standards-process.html).
Communication around Standards and Extensions happens in the [Standards Mailing List](https://mail.jabber.org/postorius/lists/standards.xmpp.org/) ([online archive](https://mail.jabber.org/hyperkitty/list/standards@xmpp.org/)).

### Proposed

The XEP development process starts by writing up an idea and submitting it to the [XMPP Editor](/about/xsf/editor-team/).
Within two weeks, the [Council](/about/xmpp-standards-foundation/#council) decides whether to accept this proposal as an Experimental XEP.

- No proposed XEPs this month.

### New

- Version 0.1.0 of [XEP-0519](/extensions/xep-0519.html) (Portable Import/Export Format for XMPP Components)
  - Accepted as Experimental by council vote on 2026-11-10 (XEP Editor (dg))
- Version 0.1.0 of [XEP-0520](/extensions/xep-0520.html) (SASL2 Terms of Service Acceptance Task)
  - Accepted as Experimental by council vote on 2026-11-10 (XEP Editor (dg))
- Version 0.1.0 of [XEP-0521](/extensions/xep-0521.html) (Jingle Audio/Video Conferences)
  - Accepted as Experimental by council vote on 2026-11-10 (XEP Editor (dg))

### Deferred

If an experimental XEP is not updated for more than twelve months, it will be moved off Experimental to Deferred. If there is another update, it will put the XEP back onto Experimental.

- No XEPs deferred this month.

### Updated

- Version 1.35.6 of [XEP-0045](/extensions/xep-0045.html) (Multi-User Chat)
  - Standardise the `muc#roomconfig_enablearchiving` field (XEP Editor)
- Version 1.1.4 of [XEP-0143](/extensions/xep-0143.html) (Guidelines for Authors of XMPP Extension Protocols)
  - Add author responsibility to the submission process. (gdk)
- Version 1.1.1 of [XEP-0338](/extensions/xep-0338.html) (Jingle Grouping Framework) 
  - Add the XML Schema. (egp)
- Version 0.6.0 of [XEP-0424](/extensions/xep-0424.html) (Message Retraction)
  - Define an optional `<reason/>` child element for `<retract/>` and `<retracted/>`, aligning this specification with its existing use in [XEP-0425](/extensions/xep-0425.html). Clients only display the reason for retractions they have processed.
  - Specify that a retraction refers to the original message and applies to all of its [XEP-0308](/extensions/xep-0308.html) corrections, and that archives replace each of them with a tombstone.
  - Specify that the tombstone of a retracted [XEP-0308](/extensions/xep-0308.html) correction keeps its `<replace/>` element.
  - Fix the XML schema so that `<retract/>` and `<retracted/>` may contain child elements, including those from other namespaces (e.g. [XEP-0425](/extensions/xep-0425.html) `<moderated/>`). As a result, `<retracted/>` can no longer contain text directly.
  - Fix the message type in the tombstone example, which is a one-on-one chat message.
  - Require supporting clients to set globally unique message IDs.
  - Make the fallback `<body/>` of a retraction optional.
  - Make the `id` attribute of `<retract/>` optional in the XML schema, so that other specifications (e.g. [XEP-0425](/extensions/xep-0425.html)) can embed the element without it, while still requiring it in retraction messages. (jcb)
- Version 0.3.2 of [XEP-0425](/extensions/xep-0425.html) (Moderated Message Retraction)
  - Fix the XML schema (jcb)
- Version 0.1.1 of [XEP-0513](/extensions/xep-0513.html) (Intentional Mention Markup)
  - Revisions based on feedback, including using [XEP-0394](/extensions/xep-0394.html), making different types of mentions more consistent between each other, using existing terminology from legacy messengers, removing the permissions form, and generally removing unneeded functionality. (snit)

### Last Call

Last calls are issued once everyone seems satisfied with the current XEP status.
After the [Council](/about/xmpp-standards-foundation/#council) decides whether the XEP seems ready, the [XMPP Editor](/about/xsf/editor-team/) issues a Last Call for comments.
The feedback gathered during the Last Call can help improve the XEP before returning it to the Council for advancement to Stable.

- No last call this month.

### Stable

- No XEP moved to stable this month.

### Deprecated

- No XEPs deprecated this month.

### Rejected

- No XEPs rejected this month.

## Spread the news

Please share the news on other networks:

- [Mastodon](https://fosstodon.org/@xmpp/)
- [Movim](https://mov.im/community/news.xmpp.org/News)
- [Bluesky](https://bsky.app/profile/xmpp.org)
- [Reddit](https://www.reddit.com/r/xmpp/)
- [LinkedIn](https://www.linkedin.com/company/xmpp-standards-foundation/)
- [YouTube](https://www.youtube.com/channel/UCf3Kq2ElJDFQhYDdjn18RuA)
- [XMPP Facebook page (unofficial)](https://www.facebook.com/jabber)

{{< newsletter-subscribe >}}

Also check out our [RSS Feed](/feeds/all.atom.xml) as well as the dedicated [XMPP Newsletter RSS feed]()!

Looking for job offers or want to hire a professional consultant for your XMPP project?
Visit our [XMPP job board](https://xmpp.work/).

### Newsletter Contributors & Translations

This is a community effort, and we would like to thank translators for their contributions.
Volunteers and more languages are welcome!
Translations of the XMPP Newsletter will be released here (with some delay).
Consider to donate to the individuals that spend their time creating this edition:

- Contributors:
  - To [this issue](/categories/newsletter/): *[cal0pteryx](https://liberapay.com/cal0pteryx/), [emus](https://liberapay.com/Echolon/), Gonzalo Raúl Nemmi, Ludovic Bocquet, [XSF Infrastructure Team](https://xmpp.org/about/xsf/infrastructure-team/)*

- Translations:
  - [French](https://linuxfr.org/tags/xmpp/public): *Adrien 'neox' Bourmault, seveso, anubis, BAud, impromptux, Benoit Sibaud, Ysabeau and Pierre Jarillon.
  
## Help to publish the XMPP Newsletter

This XMPP Newsletter is produced collaboratively by the XMPP community.
Each month's newsletter issue is drafted in this [simple pad](https://pad.nixnet.services/ohny_zvlt8sofycqic2ung).
At the end of each month, the pad's content is merged into the [XSF GitHub repository](https://github.com/xsf/xmpp.org/milestone/3).
Do not hesitate to join the discussion in our [XSF Communications Team group chat (MUC)](xmpp:commteam@muc.xmpp.org?join) and thereby help us sustain this as a community effort.
If you intend to spread the news, please consider sharing your news or events here and promote it to an audience of 8,000+ people.

## Unsubscribe from the XMPP Newsletter

For this newsletter either [log in here](https://mail.jabber.org/accounts/login/?next=/postorius/lists/newsletter.xmpp.org/) and unsubscribe or simply send an email to newsletter-leave@xmpp.org.
(If you have not previously logged in, you may need to set up an account with the appropriate email address.)

## License

This newsletter is published under [CC BY-SA license](https://creativecommons.org/licenses/by-sa/4.0/).
