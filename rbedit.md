## rbedit

A dependency-free bencode editor

### Synopsis

A statically compiled and dependency-free Bencode editor in Go, useful for command line use and scripts.

To enable bash completions add the following to your ~/.bash_profile file:

```
. <(./build/rbedit-darwin-amd64 completion bash --no-descriptions)
```

### Usage

```
rbedit [OPTIONS] COMMAND
```

### Examples

```
```

Print announce URL:

```bash
$ rbedit announce get --input ./slackware-14.2-install-d1.torrent
http://trackers.transamrit.net:8082/announce
```

```bash
# Print announce url
$ rbedit announce get --input ./slackware-14.2-install-d1.torrent
http://trackers.transamrit.net:8082/announce

# Change announce url
$ rbedit announce put --input ./slackware-14.2-install-d1.torrent --inplace http://example.com/announce
$ rbedit announce put --input ./slackware-14.2-install-d1.torrent --output ./new.torrent http://example.com/announce
```

### Options

```
  -h, --help   help for rbedit
```

### SEE ALSO

* [[rbedit announce|rbedit_announce]]	 - BitTorrent announce related commands
* [[rbedit announce-list|rbedit_announce-list]]	 - BitTorrent announce-list related commands
* [[rbedit get|rbedit_get]]	 - Get object
* [[rbedit hash|rbedit_hash]]	 - SHA256 hashing commands
* [[rbedit put|rbedit_put]]	 - Put object
* [[rbedit remove|rbedit_remove]]	 - Remove object

