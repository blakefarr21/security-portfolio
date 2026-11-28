# Linux Security Log Analysis

## Objective

Develop practical experience analyzing Linux logs, identifying authentication failures, and extracting relevant security information using command-line tools.

## Tools Used

- Ubuntu Linux
- grep
- awk
- sort
- uniq
- cat
- less

## Practical Exercises

- Reviewed Linux authentication and security logs.
- Filtered log entries for failed login attempts.
- Extracted specific fields from log entries.
- Sorted and counted repeated entries.
- Combined multiple commands using pipes.
- Saved filtered results into investigation reports.

## Commands Practiced

```bash
grep "Failed" auth.log
awk '{print $1}' access.log
sort ips.txt | uniq -c
sort -nr
less auth.log
```

## Investigation Approach

1. Identify the relevant log source.
2. Filter entries for activity of interest.
3. Extract relevant information.
4. Sort and count recurring entries.
5. Review and document findings.

## Skills Developed

- Linux log analysis
- Authentication event analysis
- Command-line data extraction
- Identification of recurring activity
- Security investigation documentation

## Cybersecurity Application

These exercises reinforce skills applicable to SOC operations, threat hunting, authentication monitoring, and incident investigations.

## Outcome

Developed practical experience filtering and analyzing Linux logs using command-line utilities in a controlled lab environment.
