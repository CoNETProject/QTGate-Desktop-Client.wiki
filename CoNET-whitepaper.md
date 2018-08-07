# The CoNET project
Become a trustworthy ally for the Internet Freedom

## 1. ABSTRACT

_“Using technology to control internet and power of its vast markets to cow and co-opt capitalist rivals, to bend and break the rules- based order” -The Economist_

_“Facebook’s privacy flap isn’t just a Facebook problem, and users might be surprised by how much data is shared” -CNBC_

_“Network structure must change to resist cyber attacks” -Warns Dr. Eric Cole_

The internet is a crucial medium through which people can express themselves and share ideas and has become an increasingly important tool through which democracy and human rights activists mobilize and advocate for political, social, and economic reform. Fearing the power of the new technologies, authoritarian states have devised subtle and not-so-subtle ways to filter, monitor, and otherwise obstruct or manipulate the openness of the internet.

Most of today’s censorship circumvention tools use the same fundamental approach: they encrypt the user’s traffic to make it look innocuous, and channel it to a proxy server located outside the censored network. This leads to a fundamental problem: Once the censor discovers the proxy server, the proxy itself becomes just another site to block. If users can find the proxy servers, the censors can too.

## 2. INTRODUCTION

CoNET takes a different approach. Use mail address to connect nodes each other rather than use IP address. CoNET design to build global network of interconnected computer within the internet that use the email protocol suite (SMTP & IMAP) via third party mail server to link devices worldwide. It’s goal is:

* Circumventing online censorship and surveillance
* Security from danger or threat online
* Stay anonymous online
* Bypass restriction and filtering
* Protect server from DDoS attack

## 2.1 Idea

CoNET idea similar as the meek that is a pluggable transport for Tor. Meek is an obfuscation layer for Tor designed to evade Internet censorship. It uses a trick called ​domain fronting to talk to a Tor relay while appearing to talk to another domain. CoNET’s node doing communication while appearing to use email system.

## 2.2 Real time communication

Normal Internet email system is used with people to doing communication. It is slow and may not used for computer system that need real time communication.

CoNET project allow computer doing real time communication each other via internet email system.

## 2.3 IMAP protocol

The Internet Message Access Protocol (IMAP) is an Internet standard protocol used by email clients to retrieve email messages from a mail server over a [TCP/IP](https://en.wikipedia.org/wiki/Internet_Message_Access_Protocol) connection. IMAP is defined by [RFC 3501](https://tools.ietf.org/html/rfc3501).

## 2.4 APPEND command

The APPEND command appends the literal argument as a new message to the end of the specified destination mailbox.

## 2.5 Draft message

IMAP support store message as draft. That has not completed composition. Draft message have not store client IP address information in message’s raw data.

![](https://cdn-images-1.medium.com/max/1200/0*3OsWxa-y6ovc20Fm)
