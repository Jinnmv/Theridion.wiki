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