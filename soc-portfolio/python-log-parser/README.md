# Python Log Parser

This is my first real Python project. I'm learning to become a security analyst, and I wanted to understand what a log file actually looks like before I touched tools like Splunk or Sentinel. So I wrote a small script that reads an SSH `auth.log` file and summarises it.

## What it does

It reads the log line by line and pulls out:

- how many failed and successful logins there were
- which IP addresses failed the most (the likely attackers)
- which usernames were targeted the most

It also flags any IP with at least a set number of failed logins, so it works as a small brute-force detection.

The sample log is made up. Most IPs come from ranges reserved for documentation (203.0.113.0/24 and 198.51.100.0/24), and 192.168.1.x is a private range, so nothing in here is real.

## How to run it

Make sure Python 3 is installed, then give it the log file and, if you want, a threshold:

```
python log_parser.py auth.log
python log_parser.py auth.log --threshold 3
python log_parser.py --help
```

The threshold is 5 failed logins unless you set it. On the sample log you should see:

```
=== AUTH LOG SUMMARY ===
Total failed logins:     5
Total successful logins: 2
Unique IPs seen:         5

Top attacking IPs (failed logins):
  203.0.113.5        3
  192.168.1.10       1
  198.51.100.7       1

Most targeted usernames:
  root               3
  admin              1
  test               1

Flagged IPs (3 or more failed logins):
  [ALERT] 203.0.113.5        3 failed logins
```

With the default threshold of 5, the flagged list says `None`, because no IP in the sample reaches 5 failures.

## What I learned

- Reading files in Python and looping through them
- Using regex to pull IPs and usernames out of messy text. Lines with "invalid user" broke my first pattern, so I made those words optional in the regex
- Counting things quickly with `collections.Counter`
- Taking a file path and options from the command line with `argparse`

## Update

I came back to this script to make it more useful. It now takes any log file as an argument instead of only reading `auth.log` from its own folder, and it flags IPs over a threshold you can change. I tested both cases: it stays quiet at the default of 5 and flags `203.0.113.5` at 3.

## What's next

- Flag a failed-then-successful login from the same IP, which would mean the brute force worked
- Add a time window, for example 5 failures in 5 minutes, like my Splunk and Sentinel rules
