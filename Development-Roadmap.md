Below is a roadmap and rough timeline for major new features and changes to django-helpdesk.

This is very much in flux, nothing set in stone yet, just ideas looking for comments! Please feel free to file a ticket if you'd like to discuss an idea, or directly add ideas to this wiki.

# Upcoming Releases

## 0.2
* Updated Bootstrap CSS and jQuery interface, better theming
* Improved unit testing (infrastructure work for easier future development)
* Improved Python 3 support, particularly for email parsing of tickets/comments
* South database migrations are deprecated
* Requires Django 1.11.x, Python 2.7 or 3.4+, Python 2 deprecated and will be removed next release

## 0.3
* Require Django 1.11.x or 2.x, Python 3.4+ (Python 2 is dropped)
* Message threading, revised UI
* Merged tickets and improved bulk actions
* Improved Django user permissions

## 0.4
* Require Django 2.x, Python 3.5+
* Generic views? (Should re-evaluate best practices when Django 2.0 is released, Django itself may change a bit in major version)

## Future (Not yet scheduled)
* Public-facing web interface overhaul, rework how we allow ticket submitters to log in and view status without accounts
* API using django-rest-framework or similar (internal django-helpdesk API was deprecated in 0.1.18, removed in 0.2)
* Move to Bootstrap CSS v4.0 once released
* Move to Font Awesome 5 Free once released

# Past Releases (Changelog)

## 0.1.18 - last update end of 2016
* The classic release, we released 0.1.18 to fix a few bugs and simple merge requests.
* Expect 0.1.18 to be the last release of the series as we move to further development.
* Supports south databases and Django prior to 1.8
* Requires Python 2.7+, some features supported on 3.3+ (but not totally official, particularly email submission of tickets)