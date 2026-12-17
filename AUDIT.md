# Automated site review: `www.reserv.com`

6 pages of `https://www.reserv.com` (and 1 address that answered an error), read on 2026-12-17 by Suite Builder's crawler in a real browser, logged out, as a first-time visitor sees them. Nothing was sent, bought or signed in to. This review reads the public site as it is served. It also observes the site's own security guards, as a visitor's browser sees them. It sends nothing and attacks nothing.

## Links that need a look (1)

Each of these links answered an error or did not answer. A person is to look at every one, whatever the site means by it: nothing here is cleared by a rule. A link leaves this list only when the team lists it, with the status it answers, in the suite's expected-links block.

- `/help-with-existing-claim` answered 404; linked from /, /legal-notice, /contact, /about, /careers and 1 more; broken (SITE-02)

**1 major, 1 minor.** Major: lets a visitor or a search engine down now. Minor: worth fixing. Info: said for the record; counts against nothing. Each finding lists every page the read saw it on.

## What this review checked

Of 41 checks, 37 ran on this crawl; 4 could not be confirmed.

<details>
<summary>The checks, by kind</summary>

Pages and links (11 of 12 ran)
- Pages that answer an error yet draw content
- Links that answer an error
- Links that redirect before they arrive
- Page titles that are shared or missing
- An address that cannot exist but answers as a page
- Chains of redirects
- Images that do not load
- Links that send visitors from https to http
- Links to other sites that lead nowhere
- Links that answer an error on purpose
- Links to other sites that did not answer the crawler
- Pages a script or a test cannot scroll: not confirmed

Markup, accessibility and search (13 of 13 ran)
- Links and buttons with nothing for a screen reader to say
- Form fields without a label
- Images with no address
- Placeholder text left on pages
- The viewport setting for phones
- Canonical links that point somewhere else
- Images without alt text
- The language each page declares
- The main heading of each page
- Links to a part of the page that is not there
- Descriptions for search results
- The year in the copyright notice
- Form fields whose only label is a placeholder

Loading and speed (4 of 7 ran)
- Scripts, style sheets and data requests that fail to load
- Errors thrown by the site's own scripts
- Pages slow to answer or to load
- Requests over plain http from an https page
- Requests to other sites' hosts that fail: not confirmed
- Pages that did not finish loading: not confirmed
- What failed for the crawler on other sites, or from no known source: not confirmed

The site's own addresses, certificate and headers (9 of 9 ran)
- Addresses of the site that do not answer
- Response headers that browsers act on
- Server software and version announced in headers
- The certificate's end date, name and trust
- Whether the http address sends visitors to https
- The sitemap
- A contact for security reports (security.txt)
- One site answering at two names
- The certificate chain, as the crawler's machine sees it

Not confirmed: the crawl file records what such a check saw only when it saw something, so it cannot show whether the check ran and found nothing, or did not run.

</details>

## What the crawl saw of the sitemap

The sitemap lists 7 addresses. 1 address of them was not linked from any page the crawl read. By kind of address, the most unseen first:

- `/*` 6 listed, 5 read, 0 linked but not read, 1 not seen; e.g. `/dataterms`
- `/` 1 listed, 1 read, 0 linked but not read, 0 not seen

A page that no page links to may be one the site stopped linking to on purpose and still hosts: it is counted here, never read. Open a few by hand to see if they belong in the tests. A page linked but not read was left by the page limit or because its kind had enough samples; a larger --max-pages reads more.

## major SITE-02 1 broken link in a closed part of the page: the site links to an address that answers an error

**Why it matters.** Each is linked only from a part of the page that is closed when it loads \(a tab, an answer or a menu that opens on a click, a link shown on hover\), on a page that shows a visitor what opens it: a closed part a visitor opens is as much the page as an open one. A visitor who opens it and follows one of these links reaches an error instead of the page promised.

**Likely fix.** Point each link at a page that exists, or bring the page back \(or redirect its old address to where it went\).

<details open>
<summary>1 link</summary>

- `/help-with-existing-claim` answered 404; linked from /, /legal-notice, /contact, /about, /careers and 1 more

</details>

## minor SITE-17 5 pages share a description with pages that differ

**Why it matters.** Search results show the description under the title; without one, the search engine picks a line of the page, often the menu or a cookie notice.

**Likely fix.** Give each page a \<meta name="description"\> of a sentence or two saying what it offers.

<details open>
<summary>5 pages</summary>

- `/` shares \`The simplicity of a TPA with the benefits of an in-house...\`
- `/legal-notice` shares \`The simplicity of a TPA with the benefits of an in-house...\`
- `/privacy-policy` shares \`The simplicity of a TPA with the benefits of an in-house...\`
- `/contact` shares \`Outcomes-oriented TPA making the entire claims ecosystem...\`
- `/about` shares \`Outcomes-oriented TPA making the entire claims ecosystem...\`

</details>

## minor SITE-24 2 security headers no page sends: unconfirmed \(what every free site checker reports\)

**Why it matters.** Each header closes off one way the site could be misused \(a downgrade to http, a script slipped in, the site framed in another to trick a click\). A missing one is a weaker defence, not a sign the site has been attacked; security reviews ask for them, and each costs a line of server configuration.

**Likely fix.** Add the missing headers in the web server or the CDN \(one setting each\), starting with Content-Security-Policy.

<details open>
<summary>2 missing headers</summary>

- `/` no page of the site sends Content-Security-Policy \(without it, nothing limits which scripts a page may run\)
- `/` no page of the site sends X-Frame-Options or frame-ancestors \(without it, another site can frame the page to trick a click\)

</details>

## minor SITE-29 The site publishes no security.txt, the file that tells security researchers whom to contact: unconfirmed \(what every free site checker reports\)

**Why it matters.** Researchers who find a security problem look for /.well-known/security.txt to know whom to tell \(RFC 9116\); without it they may not report it, or report it publicly.

**Likely fix.** Publish /.well-known/security.txt with a Contact line \(an email address or a form\) and an Expires line.

<details open>
<summary>1 address</summary>

- `/.well-known/security.txt` answered 404

</details>

Read by Suite Builder's crawler, which identifies itself in its User-Agent and obeys robots.txt.
