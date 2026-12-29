<p align="center">
  <img src="assets/banner.svg" alt="namebuster: from a website to a username list" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-ffb454?style=flat-square" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/go-1.24%2B-4a5b6d?style=flat-square" alt="Go 1.24 or newer">
  <img src="https://img.shields.io/badge/use-CTFs%20and%20authorised%20labs-10151c?style=flat-square" alt="For CTFs and authorised labs">
</p>

Point `namebuster` at a website. It crawls the whole site, finds the people mentioned in it, and prints the usernames they probably have, most likely first.

```bash
namebuster corp.htb -o users.txt
```

## What it does

```mermaid
flowchart LR
    A[URL] --> B[Pass 1<br>follow links]
    B --> C[Pass 2<br>hidden paths]
    C --> D[Pass 3<br>second look]
    D --> E[People<br>scored]
    E --> F[Usernames<br>sorted]
```

| Pass | What happens |
| --- | --- |
| **1. Links** | Follows every link on the same host, plus `robots.txt`, `sitemap.xml`, parent directories, directory listings, commented-out links and endpoints mentioned in JavaScript. |
| **2. Hidden paths** | Requests common pages nothing links to (`team`, `staff`, `about-us`, `wp-json/wp/v2/users`...) using the extensions the site really uses. Detects servers that answer `200` to everything. |
| **3. Second look** | Downloads the pages again as a mobile browser to catch content that changes, and re-reads everything with looser rules. |

Names come from visible text, `alt` and `title` attributes, HTML comments, `author` tags, JSON and JSON-LD, scripts, email addresses, image file names (`laura-bennett.jpg`), and the text **and metadata** of PDF, Word, Excel, PowerPoint and OpenDocument files.

## Install

With Go 1.24 or newer:

```bash
go install github.com/STEEGMVNN/namebuster@main
```

The binary lands in `~/go/bin`, so make sure that folder is in your `PATH`. Or build it from source:

```bash
git clone https://github.com/STEEGMVNN/namebuster
cd namebuster
go build -o namebuster .
sudo mv namebuster /usr/local/bin/
```

## Example

This is the output for the small lab site used by the [tests](main_test.go), whose index page names nobody:

```text
$ namebuster corp.htb -o users.txt
[*] Pass 1: following links from http://corp.htb
    14 pages, 12 findings
[*] Pass 2: trying common hidden paths
    2 hits, 16 pages, 15 findings
[*] Pass 3: second look with another browser and looser rules
    1 pages changed, 17 findings
[+] People
    Laura Bennett                high    /about.html
    Ana Muñoz                    high    /about.html
    Marek Dvorak                 high    /api/staff.json
    Sophie Carter                high    /staff.html
    Peter Novak                  high    /images/team/peter-novak.jpg
    Victor Hale                  high    /about.html (comment)
    Helen Keller                 medium  /files/report.docx
    ...
[+] Accounts seen as is
    hkeller                              /files/report.docx (metadata)
    l.bennett                            /about.html
[+] Accounts on the site follow: flast, f.last (placed first)
[+] 360 usernames saved to users.txt
```

Progress goes to stderr and usernames to stdout, so pipes stay clean:

```bash
namebuster corp.htb -q > users.txt
kerbrute userenum -d corp.htb --dc 10.10.10.10 users.txt
```

## Username formats

For "Laura Bennett", in this order:

| Group | Usernames |
| --- | --- |
| Most common | `lbennett` `laura.bennett` `l.bennett` `laura` `laurab` `laura.b` `laurabennett` |
| Surname first | `bennett` `bennettl` `bennett.l` `bennett.laura` `bennettlaura` |
| Other separators | `laura_bennett` `laura-bennett` `l_bennett` `l-bennett` `laura_b` `bennett_l`... |
| Short forms | `labennett` `laube` `lauben` `benlau` `lb`... |

- **It learns from the site.** If the page shows `l.bennett@corp.htb` next to "Laura Bennett", `f.last` moves to the top for everybody.
- **The list is sorted by format, not by person.** The likely guesses for all the people come before the strange ones for the first person.
- **Real names are messy.** `Ana García López` gives `agarcia` and `alopez`, `Juan de la Cruz` gives `jdelacruz` and `jcruz`, and accents are removed.
- **Lowercase only by default**, because Active Directory ignores case. Add `-case` for systems that do not.

## Options

| Option | Meaning | Default |
| --- | --- | --- |
| `-o FILE` | Save usernames to a file | screen |
| `-names` | Print people instead of usernames | off |
| `-json` | People, accounts and usernames as JSON | off |
| `-format LIST` | Only these formats, e.g. `f.last,flast` | all |
| `-level LEVEL` | Confidence needed: `high`, `medium`, `low` | `medium` |
| `-case` | Add Capitalised and UPPERCASE variants | off |
| `-passes N` | Number of passes. Above 3, it keeps revisiting while new names appear | `3` |
| `-w FILE` | Your own wordlist for hidden paths | built in |
| `-depth N` / `-max N` | Link depth / page limit | `8` / `1000` |
| `-t N` / `-delay D` / `-timeout D` | Parallel requests / wait after each / time limit | `10` / `0` / `10s` |
| `-H "K: V"` | Extra header, repeatable (`Cookie`, `Host`...) | none |
| `-proxy URL` | Go through a proxy such as Burp | none |
| `-k` | Accept invalid TLS certificates | off |
| `-v` / `-q` | Show every request / show no progress | off |

It also accepts names or files instead of a URL:

```bash
namebuster "Laura Bennett, Omar Vidal" -format f.last,flast
namebuster employees.txt
namebuster brochure.pdf -names
```

## No luck?

1. Run it with `-level low` and read the list of people yourself. Unusual names may score low.
2. Check whether it warned about a redirect to a hostname that is missing from `/etc/hosts`.
3. Give it a bigger wordlist with `-w`.
4. Pages drawn entirely by JavaScript in the browser are not rendered, and text inside images is not read. Open the site and pass the names by hand.

## Responsible use

The second pass sends hundreds of requests, so it is noisy. Use it only on CTFs, labs and systems you have permission to test. It stays on the host you give it, only sends `GET` requests, and skips links that look like logout or delete actions.

## Credits

Based on [namebuster](https://github.com/benbusby/namebuster) by [Ben Busby](https://github.com/benbusby), whose commit history is kept here. Version 2 rewrites the crawler, the name detection and the username generation. First names and surnames come mostly from the 1990 US Census lists, through the [names](https://pypi.org/project/names/) package.

Released under the [MIT license](LICENSE).
