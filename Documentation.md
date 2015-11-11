## Command line parameters
* config file path (`-c` / `--config`)
* feeds directory/file path (override config) (`-f` / `--feeds-path`)
* DB:
  * username (`-du` / `--db-username`)
  * password (`-dp` / `--db-password`)
  * database (`-db` / `--db-name`)
  * hostname (`-dh` / `--db-hostname`)
  * port (`-dp` / `--db-port`)
* HTTP:
  * threads (`-ht` / `--downloader-threads`)
  * buffer (`-hb`)
* Workers:
  * count (`-wcn` `--workers-count`)
  * capacity (`-wcp` / `--workers-capacity`)

*Services*:
* Crawler (`-C` / `--Crawler`)
* Mapper (`-M` / `--Mapper`)
* API (`-A` / `--Api`)

* Test run, doesn't write to DB (`-t` / `--test`)

*Logging*:
* Verbose, prints reach logging to console (`-v` / `--verbose`)
* Debug mode (`-d` / `--debug`) - puts internal information for debugging
* Extended logging (separate per threads) .. need to think (`-l`)
* Silent (`-s` / `--silent`) no output logging

*DB*
* Truncate prices (supported by command line only)
* Drop everything (supported by command line only)

## Logging
### Console Log

format:
```
<%fac%.%sev%>%proto_ver% %timestamp% %hostname% %appname% %procid(-)% %msgid(-)% %structured_data% message object size
```
#### facility
facility: `16`-`23` for local use

#### severity
  * `0` **Emergency**: system is unusable (not used)
  * `1` **Alert**: action must be taken immediately (not used)
  * `2` **Critical**: critical conditions
  * `3` **Error**: error conditions
  * `4` **Warning**: warning conditions
  * `5` **Notice**: normal but significant condition
  * `6` **Informational**: informational messages
  * `7` **Debug**: debug-level messages

#### protocol version
Syslog standard version. `1` - for now.

#### timestamp
e.g.: `2015-10-11T22:14:15.003Z`

#### hostname
From the RFC 5424:

1. FQDN
2. Static IP address
3. hostname
4. Dynamic IP address
5. the NILVALUE (`-`)

#### application name
just an application name (e.g.: Theridion.Crawler, Theridion.Web)

#### process id
Application module name

#### Message ID
Message type (e.g. `TCPIN`, `TSPOUT`)

#### Structured data


* Appname - application name (Theridion.Crawler / Theridion.WebServer / Theridion.Mapper)
* procid - application module
* msgid - message type - TBD - define message categories
structured data (DEBUG only) `[exampleSDID@32473 iut="3" eventSource="Application" eventID="1011"] [examplePriority@32473 class="high"]`

example
```log
<164>1 2015-10-11T22:14:15.003Z Theridion.Crawler Worker#1 - 
```

### File Log


### Log levels
| ID | SYSLOG LEVEL | DESCRIPTION | EXAMPLE |
|----|--------------|-------------|---------|
| DEBUG | 7 | Information useful to developers for debugging the application| |
| INFO | 6 | Normal operational messages that require no action | An application has started, paused or ended successfully |
| NOTICE | 5 | Events that are unusual, but not error conditions| |
| WARNING | 4 | May indicate that an error will occur if action is not taken | A non-root file system has only 2GB remaining |
| ERROR | 3 | Error conditions | An application has exceeded its file storage limit and attempts to write are failing |
| CRITICAL | 2 | Critical conditions | A failure in the system's primary application |
| ALERT | 1 | Should be corrected immediately (Not used) | Loss of the primary ISP connection |
| EMERGENCY | 0 | System is unusable | This level should not be used by applications |

* https://en.wikipedia.org/wiki/Syslog
* https://tools.ietf.org/html/rfc5424