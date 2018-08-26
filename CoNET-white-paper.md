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

CoNET idea similar as the [meek](https://trac.torproject.org/projects/tor/wiki/doc/meek) that is a pluggable transport for Tor. Meek is an obfuscation layer for Tor designed to evade Internet censorship. It uses a trick called ​domain fronting to talk to a Tor relay while appearing to talk to another domain. CoNET’s node doing communication while appearing to use email system.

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
```
Content-Type: application/octet-stream
Content-Disposition: attachment
Message-ID:<71ec0943–62f3–4866-b815–576260b31b25@>gmail.com
Content-Transfer-Encoding: base64
MIME-Version: 1.0
Content-Length: 9

Detail is
```

## 2.6 IDLE command

IMAP requires a client to poll the server for changes to the selected mailbox (new mail, deletions). IDLE is an IMAP protocol extension. It allows an IMAP client to indicate to the server that it is ready to accept real-time notifications about the changes (e.g. new message) in the currently selected folder. It also helps some real-time applications based on IMAP. It is defined by [RFC 2177](https://tools.ietf.org/html/rfc2177).

## 2.7 Fetch command

IMAP FETCH command retrieves data associated with a message in the mailbox. The data items to be fetched can be either a single atom or a parenthesized list. It is defined by [RFC 3501](https://tools.ietf.org/html/rfc3501).

## 2.8 Real time communication

Two IMAP clients may establish a real time communication via third party email server use standard IMAP protocol.

![](https://cdn-images-1.medium.com/max/1600/0*tp5oTXEcgRtzZiAe)

## 2.9 tunneling

IMAP protocol were half duplex, meaning that they could not send and receive data at the same time. We establishes two independent simplex tunnels for traffic to traverse the network to and from each node.

![](https://cdn-images-1.medium.com/max/1600/0*v8OYH85Eb0CCTbGd)

## 2.10 PGP message

[Pretty Good Privacy (PGP)](https://en.wikipedia.org/wiki/Pretty_Good_Privacy) is an encryption program that provides cryptographic privacy and authentication for data communication. PGP is used for signing, encrypting, and decrypting texts, emails, files, directories, and whole disk partitions and to increase the security of e-mail communications. PGP and similar software follow the OpenPGP standard ([RFC 4880](https://tools.ietf.org/html/rfc4880)) for encrypting and decrypting data.

## 2.11 End-to-End encryption communication
![](https://cdn-images-1.medium.com/max/1600/1*sZxg-0Tb60GdsXCJHHhh5w.png)

## 2.12 Legality

The laws are largely targeted at spammers and are designed to prevent them from acquiring people’s email addresses without their permission and spamming them with unsolicited emails. CoNET user have warning and risk agreement when they send connect request email to CoNET that include IMAP account name and password.

CoNET platform is normal email client software like Outlook or others. It use standard IMAP protocol to connect and reading or writing draft message to email server that have not sent.All message is based on OpenPGP standard format. Email provider may not censor message detail. Also the IMAP protocol standard is allow email client may multi connect to a email account.

CoNET server side also as mail client that authorized form client to access their email account. It similar as Outlook or Gmail online mail service that can add mail account to connect other mail service.
![](https://cdn-images-1.medium.com/max/1600/1*6zhI054HBI2_YKB4Qnj3Qg.png)

## 2.13 Data bandwidth limit

Some email provide have IMAP use limit. The gmail have bandwidth limits that allow 2500MB download and 500MB upload per day. If user used gmail account that only may use 250MB data transfer per day with CoNET. Because CoNET technology need two way to uploading data. ( client — upload → Gmail — download → CoNET, CoNET — upload → Gmail — download → user. )

## 2.14 IDLE is not available or IDLE have delay

IDLE command is not available for every IMAP server like Yahoo mail server does not support it. CoNET can use NOOP command to poll the new message when mail server have not support IDLE. The IDLE response is not always immediate like Gmail it have more 4s delay.

## 3. THE CoNET
![](https://cdn-images-1.medium.com/max/1200/0*qcR5hT6TRvNBWGA-)

CoNET is a virtual network within Internet that allow nodes keep anonymous use email address find each other (routing with email address rather than IP address). CoNET is hard to be blocked by online censorship. All node doing communication in CoNET using PGP encrypt End to End message. [CoNET](https://github.com/QTGate/CoNET) is open source publish at Github.

CoENT’s licenses is MIT under the OPI approved.

## 4. THE CoNET PLATFORM

![](https://cdn-images-1.medium.com/max/1600/0*s_vmPXawB9MV2x00)

Client may keep their online privacy, security and freedom of internet after connected CoNET. CoNET platform provides a series of APPs allow client easy to use CoNET technology. [CoNET platform](https://github.com/QTGate/QTGate-Desktop-Client) is open source publish at Github.

CoENT platform’s licenses is MIT under the OPI approved.

## 4.1 The CoGate

Advanced efficient high speed private custom gateway service. (Available)

CoGate startup a local proxy server that acts as an intermediary for requests from clients seeking resources from CoGate gateway server after connected CoGate gateway server. CoGate disguise the VPN traffic looks like HTTP protocol, Ability to pass thru online censorship while providing secure and private access to the open internet, anywhere in the world.

IP-Shifting: IPs don’t stay the same, they automatically refresh every 2 hours. No one stays on a website all day. Make it look like users are surfing and further help bypass detection.
Multi-gateway: Using multiple gateways helps to further obfuscate traffic and decentralized bandwidth.
Short connect: CoGate’s VPN access action same as access a web server, with short open/closed connections to gateway servers. While Traditional VPN tunnel looks like it’s always maintaining a connection, that makes it easy to detect.

## 4.2 The CoMsg

Decentralized social media.

## 4.3 The CoBox

![](https://cdn-images-1.medium.com/max/1200/0*uKu7MLFo5ln5jwrI)

Secure and privacy file storage. User may storage any kind file to draft message in multi email accounts.

## 4.4 The CoMail

Secure email client support IMAP and SMTP protocol, provide signature and encrypted email.

## 4.5 Co for Twitter:

Support End to End encrypted Twitter message.

## 5. COMPETITIVE LANDSCAPE

![](https://cdn-images-1.medium.com/max/1600/1*j8xAqMjAETMnJiM6TtL92A.png)

## 6. CoNET MILESTONES

![](https://cdn-images-1.medium.com/max/1600/1*xri4k5AirlGlii78kZTHKw.png)

## 7.CoNET TARGET POPULATION

CoNET strives to strengthen internet freedom and promote human rights by circumventing repressive censorship and surveillance, improving related digital security capabilities, and contributing to the overall health of the internet. Because freedom of speech is most import thing that let world be better. Online censorship hard to find out and block CoNET communication. CoNET provide more safety, secure and privacy for user.

* Have not freedom of Internet
* Sexual minorities
* Ethnic minorities
* Activists
* Journalists
* Advocacy groups/NGOs
* Entrepreneurs
* Government