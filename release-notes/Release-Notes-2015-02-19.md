# Release Candidate 2015-02-19

## platform
- Missing migration to add the field origin to instructor email queries (Jim)
- hard start/stop times to video player (ataki)
- Update keyword sub docstring to include course announcements (Kevin Luo)
- Bugfix for Firefox compatibility. Used JQuery text selectors and passed in the event as arguments to event handlers (Jim Cai)
- Fixed wording in email widget instructions (Jim Cai)
- Bugfix for making sure bulk email intermediary queries for instructor student selection  don't show up in the email widget. More efficient deletion of completed queries. (Jim Cai)
- Add shib support for suclass (Kevin Luo)
- Add management command to update/sync usernames (Azim Pradhan)
- Switch metrics tab API client initialization to non-deprecated config param (dylanrhodes)
- Revert deprecated aws and common config params to original state (dylanrhodes)
- Fix inline analytics after date format was deprecated. (David Adams)
- Make keyword modal dynamic and add new keyword (Kevin Luo)

## configuration
- Add the ability to embargo users based on CIDR blocks. (Feanil Patel)
