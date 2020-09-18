# OWASP Maryam

**OWASP Maryam** is an **Open-source intelligence(OSINT)** and **Web-based Footprinting** modular framework based on the Recon-ng core and written in Python.

**If you want**
* Extracts Emails, Docs, Subdomains, Social networks from search engines
* Extracts Links, CSS and JS files, CDN links, Emails, Keywords from Web Source
* Find and Brute force DNS, TLD and important directories and files
* Crawl Web Pages and search your RegExp
* Identify WebApps, WAF, Interesting and important files

**Use Maryam**

***
# Instal
>    `git clone https://github.com/saeeddhqan/Maryam.git`

>    `cd Maryam`

>    `pip install -r requirements`

>    `chmod +x maryam`

>    `./maryam`

**Requirements**
* requests

# Quick Guide

### Help options
*   `help` or `?`
*   or `help <command-name>` for help your command

### Show modules
*   `show modules`

### Use modules
*   `use <module-name>` or `load <module-name>`

### Show set options
*   `show options`

### Set an option
*   `set <option-name> <value>`
*   Example `set VERBOSITY 2`

### Run selected module
*   `run`

### To add a variable
*   `var <$name> <value>`
*   Example `var $hunter_key XXXXXXXXXXXXXXXX`
*   To use it, write `set HUNTER_KEY $hunter_key`
*   To show all of variables write `var list` command
*   To delete a variable write `var delete <var-name>`

### To get report from modules output 
*   Set 'output' option with True: `set output True`
*   Or use '--output switch': `wapps -d domain.com --output`
*   And next, use `report` command: `report <format> <file-name-for-output> <module-name>`
*   Rxample `report <format> pdf_docs osint/docs_search localhost`

### Show history commands
*   `history all`

### Modules search
*   `search <string>`

### record commands
*   `record start <file-name>`
*   To stop `record stop`

### Store all outputs
*   `spool start <file-name>`
*   To stop it `spool stop`

### Run commands from file
*   `resource <commands-file-name>`

### Run shell command
*   `shell <command>` or `! <command>` or `<command>`

### Reload all modules
*   `reload`


### Config the connections
*   See the options `show options`
*   And set the options `set TIMEOUT 2.5`

### To use random user-agent 
*   `set RAND_AGENT true`

***

# Examples

### To searching a RegExp to the web pages
> `python maryam`

> `use footprint/crawl_pages`

> `set url example.com`

> `set regex https?://[A-z0-9\._\/\-?=]+`

> If you want to crawl in the more pages:`set crawl True`

> If you want to get keywords, emails and etc:`set more True`

### Gain pdf files from search engine
> `python maryam`

> `use osint/docs_search`

> `set company EXAMPLE`

> `set type pdf`

> `set limit 5`

> `set count 50`

> `set metacrawler True`

> `run`

### DNS brute force
> `./maryam`

> `use osint/dns_search`

> `set dnsbrute True`

> `set wordlist mylist.txt`

> `set host example.com`

> `run`

## Extract links and save data and get json report
> `./maryam`

> `crawler -d <DOMAIN> --output`

> `report json output_file_name osint/crawler`

