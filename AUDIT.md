# Automated site review: `www.corgi.insure`

68 pages of `https://www.corgi.insure`, read on 2026-12-17 by Suite Builder's crawler in a real browser, logged out, as a first-time visitor sees them. Nothing was sent, bought or signed in to. This review reads the public site as it is served. It also observes the site's own security guards, as a visitor's browser sees them. It sends nothing and attacks nothing.

**2 major, 1 minor.** Major: lets a visitor or a search engine down now. Minor: worth fixing. Info: said for the record; counts against nothing. Each finding lists every page the read saw it on; the read is a sample of a big site, so a finding can reach further than it lists.

## What this review checked

Of 41 checks, 39 ran on this crawl; 2 could not be confirmed.

<details>
<summary>The checks, by kind</summary>

Pages and links (11 of 12 ran)
- Pages that answer an error yet draw content
- Links that answer an error
- Links that redirect before they arrive
- Page titles that are shared or missing
- An address that cannot exist but answers as a page
- Chains of redirects
- Images that do not load: 60 of the 208 images seen were asked, the site's own first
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

Loading and speed (6 of 7 ran)
- Scripts, style sheets and data requests that fail to load
- Errors thrown by the site's own scripts
- Pages slow to answer or to load
- Requests over plain http from an https page
- Requests to other sites' hosts that fail
- Pages that did not finish loading: not confirmed
- What failed for the crawler on other sites, or from no known source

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

The sitemap lists 196 addresses. 0 addresses of them were not linked from any page the crawl read. By kind of address, the most unseen first:

- `/blog/*` 89 listed, 18 read, 71 linked but not read, 0 not seen
- `/careers/*` 69 listed, 14 read, 55 linked but not read, 0 not seen
- `/customers/*` 5 listed, 3 read, 2 linked but not read, 0 not seen
- `/*` 30 listed, 30 read, 0 linked but not read, 0 not seen
- `/press-releases/*` 2 listed, 2 read, 0 linked but not read, 0 not seen
- `/` 1 listed, 1 read, 0 linked but not read, 0 not seen

A page that no page links to may be one the site stopped linking to on purpose and still hosts: it is counted here, never read. Open a few by hand to see if they belong in the tests. A page linked but not read was left by the page limit or because its kind had enough samples; a larger --max-pages reads more.

## major SITE-07 2 links and buttons on 1 page have nothing for a screen reader to say

**Why it matters.** A blind visitor hears only "link" or "button", with no idea where it goes or what it does. Accessibility audits flag it under WCAG 4.1.2 \(Name, Role, Value\), the standard that laws such as the ADA and the European Accessibility Act are commonly measured by; an automated read shows a likely barrier, not a legal finding, so a person confirms each one.

**Likely fix.** Give each one words: visible text, an aria-label, or an alt on the image inside it \(an icon link to a cart: aria-label="Cart"\).

<details open>
<summary>2 links and buttons</summary>

- `/press-releases/series-b` \`\<a `` href="https://www.linkedin.com/company/corgi-insurance">` ``
- `/press-releases/series-b` \`\<a `` href="https://x.com/UseCorgi">` ``

</details>

## major SITE-20 2 scripts, style sheets and data requests on 57 pages failed to load

**Why it matters.** A script or style sheet that does not load leaves part of the page unstyled or not working: a menu that does not open, a button that does nothing, a list that never fills. Visitors see it; nothing tells the site's owner.

**Likely fix.** Point each at a file that exists \(a path changed in a release is the usual cause\), or remove the reference.

<details open>
<summary>2 scripts, style sheets and data requests</summary>

- `/` /docs/Corgi%20Privacy%20Policy.pdf \(404\), on 57 pages: /, /startup-insurance, /blog/startup-insurance-guide-for-founders and 54 more
- `/` /docs/Corgi%20Terms%20of%20Service.pdf \(404\), on 57 pages: /, /startup-insurance, /blog/startup-insurance-guide-for-founders and 54 more

</details>

## minor SITE-35 Requests to 1 host of other sites failed during the crawl, as seen from the crawler's machine and network

**Why it matters.** A script on the page asked another site's host for data \(a third party's logging, analytics or a widget\) and got an error or no answer. This was seen from the crawler's own machine and network only: an ad blocker, the region, DNS filtering or the crawler's own network can cause the same failure, and it may not fail for real visitors. The crawl cannot tell whether a page needs the answer. Where the crawl looked the name up from here, the line says so; "does not resolve" is stronger than "the requ…

**Likely fix.** If a name does not resolve, the host is probably gone: remove its snippet or tag from the site. Otherwise open the page from an ordinary browser and network; if the request works there, there is nothing to fix.

<details open>
<summary>1 host</summary>

- `/` \`api.factors.ai\`: 68 pages asked it for data and the request failed \(429\); the name resolves from here, so the request failed for another reason

</details>

## info SITE-39 1 link to another site did not answer the crawler: unconfirmed \(many sites block automated visitors\); open it in a browser

**Why it matters.** Many sites block an automated visitor, or answer it slowly, while they answer a person: the crawler cannot tell a site that turned it away from one that is down, so this is not said as a fact.

**Likely fix.** Open each in a browser. If it does not load there either, point the link at where the page lives now, or take it out.

<details open>
<summary>1 link</summary>

- `https://www.nasdaq.com/events/corgi-rings-opening-bell` no answer in time, asked twice; linked from /featured-articles

</details>

Read by Suite Builder's crawler, which identifies itself in its User-Agent and obeys robots.txt.
