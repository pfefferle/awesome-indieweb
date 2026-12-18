![IndieWeb](media/indieweb-logo.svg)

# Awesome IndieWeb [![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)

> A curated list of awesome IndieWeb stuff

---

The IndieWeb is a people-focused alternative to the ‘corporate web’.

* [What is the IndieWeb?](https://indieweb.org)
* [Why](https://indieweb.org/why)
* [Principles](https://indieweb.org/principles)
* [Getting Started](https://indieweb.org/Getting_Started)

## Contents

* [Specs](#specs)
* [Articles](#articles)
* [Platforms](#platforms)
* [Services](#services)
* [Clients](#clients)
* [Testing Tools](#testing-tools)
* [Plugins](#plugins)
* [Libraries](#libraries)
* [Directories](#directories)
* [Community](#community)

## Specs

* [IndieAuth](https://indieauth.spec.indieweb.org/) - An identity layer on top of OAuth 2.0 that lets you sign in to sites and apps with your own domain.
* [Microformats 2](https://microformats.org/wiki/microformats2) - microformats are HTML for marking up people, organizations, events, locations, blog posts, products, reviews, resumes, recipes etc.
* [Micropub](https://micropub.net) - Micropub is an open API standard that is used to create posts on one's own domain using third-party clients.
* [Microsub](https://indieweb.org/Microsub-spec) - A draft API that separates feed readers from the server that manages the subscriptions.
* [RelMeAuth](https://microformats.org/wiki/RelMeAuth) - RelMeAuth is a proposed open standard for using rel-me links to profiles on OAuth supporting services to authenticate via either those profiles or your own site.
* [Webmention](https://webmention.net) - Webmention is a simple way to notify any URL when you link to it from your site.
* [WebSub](https://www.w3.org/TR/websub/) - A W3C Recommendation for real-time updates between publishers and subscribers, formerly known as PubSubHubbub.

## Articles

### English

* [My IndieWeb Journey](https://ohhelloana.blog/my-indieweb-journey/) (Ana Rodrigues / 08-2025)
* [The indieweb is for everyone](https://werd.io/the-indieweb-is-for-everyone/) (Ben Werdmuller / 01-2024)
* [POSSE: a better way to post on social networks](https://www.theverge.com/2023/10/23/23928550/posse-posting-activitypub-standard-twitter-tumblr-mastodon) (David Pierce / 10-2023)
* [Autonomy Online: A Case For The IndieWeb](https://www.smashingmagazine.com/2020/08/autonomy-online-indieweb/) (Ana Rodrigues / 08-2020)
* [Into the Personal-Website-Verse](https://matthiasott.com/articles/into-the-personal-website-verse) (Matthias Ott / 05-2019)
* [Webmentions: Enabling Better Communication on the Internet](https://alistapart.com/article/webmentions-enabling-better-communication-on-the-internet/) (Chris Aldrich / 07-2018)
* [Sending your First Webmention from Scratch](https://aaronparecki.com/2018/06/30/11/your-first-webmention) (Aaron Parecki / 06-2018)
* [An IndieWeb reader: My new home on the internet](https://aaronparecki.com/2018/04/20/46/indieweb-reader-my-new-home-on-the-internet) (Aaron Parecki / 04-2018)
* [Indie web building blocks](https://adactio.com/articles/7698) (Jeremy Keith / 10-2014)

### German

* [Eine POSSE!](https://notiz.blog/2019/09/18/eine-posse/) (Matthias Pfefferle / 09-2019)
* [INDIEWEB — UNSERE DATEN. UNSER NETZ.](https://web.archive.org/web/20180425043001/http://nueww.de/blog/article/Post/show/indieweb-unsere-daten-unser-netz-96/d9b831d86e233f016654c5f4cf56618d/) (Joschi Kuphal / 02-2016)
* [Rise of the IndieWeb](https://web.archive.org/web/20201130234618/https://screengui.de/26/indieweb) (Matthias Pfefferle / 03-2015)
* [indieweb und reclaim social media](https://wirres.net/article/articleview/7046/1/6/) (Felix Schwenzel / 01-2014)

## Platforms

* [GoBlog](https://goblog.app) ([GitHub](https://github.com/jlelse/GoBlog)) - A simple blogging system written in Go.
* [Indiekit](https://getindiekit.com) ([GitHub](https://github.com/getindiekit/indiekit)) - A Node.js server that publishes content to your website via Micropub and shares it on social networks.
* [IndieWeb for WordPress](https://wordpress.org/plugins/indieweb/) ([GitHub](https://github.com/indieweb/wordpress-indieweb)) - Helps you establish your IndieWeb identity by extending the user profile to provide rel-me and h-card fields. It also includes a bundled installer for a core set of IndieWeb-related plugins.
* [Known](https://withknown.com) ([GitHub](https://github.com/idno/idno)) - A social group platform.
* [Micro.blog](https://micro.blog) - A hosted blogging service and community, with support for your own domain.
* [Pagecord](https://pagecord.com) ([GitHub](https://github.com/lylo/pagecord)) - A minimal, open source blogging platform, available as a hosted service.
* [Tanzawa](https://github.com/jamesvandyne/tanzawa) - A blogging system designed for the IndieWeb that focuses on sustainability.

## Services

* [Aperture](https://aperture.p3k.io) ([GitHub](https://github.com/aaronpk/Aperture)) - A hosted Microsub server that collects the feeds you follow (beta, keeps the last 7 days).
* [Bridgy](https://brid.gy) ([GitHub](https://github.com/snarfed/bridgy)) - Bridgy pulls comments and likes from social networks back to your web site. You can also use it to publish your posts to those networks.
* [Bridgy Fed](https://fed.brid.gy) ([GitHub](https://github.com/snarfed/bridgy-fed)) - Connects websites, the Fediverse and Bluesky, so people can follow and reply to your site from there.
* [Granary](https://granary.io) ([GitHub](https://github.com/snarfed/granary)) - Converts data between social networks and formats like microformats2, ActivityStreams, Atom and JSON Feed.
* [IndieAuth.com](https://indieauth.com) - Sign in with your domain name
* [IndieLogin.com](https://indielogin.com) ([GitHub](https://github.com/aaronpk/indielogin.com)) - Adds web sign-in to your app, so that users can log in with their own domain.
* [OwnYourSwarm](https://ownyourswarm.p3k.io) ([GitHub](https://github.com/aaronpk/OwnYourSwarm)) - Posts your Swarm check-ins to your website via Micropub.
* [Telegraph](https://telegraph.p3k.io) ([GitHub](https://github.com/aaronpk/Telegraph)) - An API for sending Webmentions.
* [webmention.app](https://webmention.app) ([GitHub](https://github.com/remy/wm)) - Finds the links in your posts and sends the outgoing Webmentions for you.
* [Webmention.io](https://webmention.io) ([GitHub](https://github.com/aaronpk/webmention.io)) - Webmention.io is a hosted service created to easily handle webmentions (and legacy pingbacks) on any web page.
* [webpage-webmentions](https://webmention.herokuapp.com) ([GitHub](https://github.com/voxpelli/webpage-webmentions)) - A hosted Disqus-like comment service that enables WebMention receiving on any kind of site.
* [Nuchronic](https://nuchronic.uk) ([GitHub](https://github.com/thechelsuk/uk.nuchronic)) - A webring and aggregator for chronically ill people on the IndieWeb, collecting their blogs, podcasts and YouTube channels in one place.

## Clients

* [indiebookclub](https://indiebookclub.biz) ([GitHub](https://github.com/gRegorLove/indiebookclub)) - Track the books you are reading and post them to your site via Micropub.
* [Micropublish](https://micropublish.net) ([GitHub](https://github.com/barryf/micropublish)) - A Micropub client to create, update, delete and undelete posts.
* [Monocle](https://monocle.p3k.app) ([GitHub](https://github.com/aaronpk/Monocle)) - A reader for Microsub servers.
* [Omnibear](https://omnibear.com) ([GitHub](https://github.com/omnibear/omnibear)) - A Micropub browser extension.
* [Quill](https://quill.p3k.app) - A Micropub client for notes, articles, photos, events, bookmarks and more.
* [Sparkles](https://sparkles.sploot.com) ([GitHub](https://github.com/benjifs/sparkles)) - A web-based Micropub client.

## Testing Tools

* [IndieAuth Rocks](https://indieauth.rocks) - A test suite for IndieAuth implementations.
* [IndieWebify Me](https://indiewebify.me) ([GitHub](https://github.com/indieweb/indiewebify-me)) - Tools to help you get the best out of your indieweb site.
* [Micropub Rocks](https://micropub.rocks) ([GitHub](https://github.com/aaronpk/micropub.rocks)) - A test suite and debugging utility for Micropub.
* [pin13](https://pin13.net) - Shows how a page is read by a microformats2 parser.
* [Webmention Rocks](https://webmention.rocks) ([GitHub](https://github.com/aaronpk/webmention.rocks)) - A validator and test suite for Webmention.
* [WebSub Rocks](https://websub.rocks) ([GitHub](https://github.com/aaronpk/websub.rocks)) - A test suite and debugging utilities for WebSub.

## Plugins

### Craft CMS

* [Webmention](https://plugins.craftcms.com/webmention) ([GitHub](https://github.com/matthiasott/webmention))

### Eleventy

* [eleventy-cache-webmentions](https://github.com/chrisburnell/eleventy-cache-webmentions)

### Jekyll

* [jekyll-webmention_io](https://aarongustafson.github.io/jekyll-webmention_io/) ([GitHub](https://github.com/aarongustafson/jekyll-webmention_io))

### Kirby

* [IndieConnector](https://maurice-renck.de/kirby/indieconnector) ([GitHub](https://github.com/mauricerenck/indieConnector))

### WordPress

* [ActivityPub](https://wordpress.org/plugins/activitypub/) ([GitHub](https://github.com/Automattic/wordpress-activitypub))
* [Friends](https://wordpress.org/plugins/friends/) ([GitHub](https://github.com/akirk/friends))
* [IndieAuth](https://wordpress.org/plugins/indieauth/) ([GitHub](https://github.com/indieweb/wordpress-indieauth))
* [IndieBlocks](https://wordpress.org/plugins/indieblocks/) ([GitHub](https://github.com/janboddez/indieblocks))
* [Micropub](https://wordpress.org/plugins/micropub/) ([GitHub](https://github.com/indieweb/wordpress-micropub))
* [Post Kinds](https://wordpress.org/plugins/indieweb-post-kinds/) ([GitHub](https://github.com/dshanske/indieweb-post-kinds))
* [Simple Location](https://wordpress.org/plugins/simple-location/) ([GitHub](https://github.com/dshanske/simple-location))
* [Syndication Links](https://wordpress.org/plugins/syndication-links/) ([GitHub](https://github.com/dshanske/syndication-links))
* [Webmention](https://wordpress.org/plugins/webmention/) ([GitHub](https://github.com/pfefferle/wordpress-webmention))
* [WebSub](https://wordpress.org/plugins/pubsubhubbub/) ([GitHub](https://github.com/pubsubhubbub/wordpress-pubsubhubbub))

## Libraries

### Go

* [indielib](https://github.com/hacdias/indielib) - An IndieWeb toolkit.
* [microformats](https://github.com/willnorris/microformats) - A microformats parser.
* [webmention](https://github.com/willnorris/webmention) - A library and command line tool for sending Webmentions.

### JavaScript

* [microformats-parser](https://github.com/microformats/microformats-parser) - A microformats2 parser for Node.js and the browser.
* [webmention.js](https://github.com/PlaidWeb/webmention.js) - Shows Webmentions from Webmention.io on your pages.

### PHP

* [indieauth-client-php](https://github.com/indieweb/indieauth-client-php) - Helper methods and a sample implementation for IndieAuth clients.
* [mention-client-php](https://github.com/indieweb/mention-client-php) - Sends Webmentions and Pingbacks.
* [php-mf2](https://github.com/microformats/php-mf2) - A microformats2 parser.
* [XRay](https://github.com/aaronpk/XRay) - Returns structured data from any URL.

### Python

* [django-webmention](https://github.com/easy-as-python/django-webmention) - Webmention support for Django projects.
* [mf2py](https://github.com/microformats/mf2py) - A microformats2 parser.

### Ruby

* [microformats-ruby](https://github.com/microformats/microformats-ruby) - A microformats and microformats2 parser.
* [webmention-client-ruby](https://github.com/indieweb/webmention-client-ruby) - Sends and verifies Webmentions.

## Directories

* [BlogScroll](https://blogscroll.com) - An open directory of personal sites and blogs, maintained on GitHub.
* [indieblog.page](https://indieblog.page) - Opens a random post from a personal blog.
* [IndieWeb Webring](https://xn--sr8hvo.ws) - A webring for personal websites.
* [Kagi Small Web](https://kagi.com/smallweb) ([GitHub](https://github.com/kagisearch/smallweb)) - Browse recent posts from a public list of small, independent sites.
* [ooh.directory](https://ooh.directory) - A collection of blogs, sorted by topic.
* [PersonalSit.es](https://personalsit.es) ([GitHub](https://github.com/xdesro/personalsit.es)) - An open source directory of personal sites that can be filtered by tag.
* [Search My Site](https://searchmysite.net) ([GitHub](https://github.com/searchmysite/searchmysite.net)) - A search engine for personal websites.
* [theindex.fyi](https://theindex.fyi) - A directory of IndieWeb and small web directories.
* [UberBlogr](https://uberblogr.de) - A German-language webring for personal blogs.
* [Ye Olde Blogroll](https://blogroll.org) - A human-curated list of personal and independent blogs.

## Community

* [Homebrew Website Club](https://indieweb.org/Homebrew_Website_Club) - Regular meetups for people who work on their personal websites.
* [IndieNews](https://news.indieweb.org/en) - A news aggregator for IndieWeb-related posts, also available [in German](https://news.indieweb.org/de).
* [IndieWeb Carnival](https://indieweb.org/IndieWeb_Carnival) - A monthly blogging event with changing hosts and topics.
* [IndieWeb Chat](https://chat.indieweb.org) - The archive of the community chat.
* [IndieWeb Events](https://events.indieweb.org) - A calendar of upcoming online and in-person events.
* [IndieWebCamps](https://indieweb.org/IndieWebCamps) - Events to discuss, design and build personal websites together.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
