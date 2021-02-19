This page describes what types of content is acceptable to submit to this project
for inclusion. Please note that the purpose of this project is not to be a vulnerability
disclosure mechanism, but rather a forum for sharing general security reviews of open source
components.

For reviews that describe or reference vulnerabilities:

- Vulnerabilities must already be disclosed publicly (preferably via a CVE) **AND** either
  (a) it must be fixed OR (b) at least 90 days must have passed since it was publicly disclosed.

For reviews that *don't* describe or reference vulnerabilities, all content should be acceptable.

### Examples

The following examples attempt to illustrate the policy above:

#### Acceptable Submissions

* Reviewer found no security vulnerabilities in a project.
* Reviewer found a new vulnerability, reported it to the author, and it was fixed. *Note that
  since it was fixed, it meets the "publicly disclosed" part of the policy
  above, even though we'd prefer CVEs or another disclosure mechanism to be
  used and referenced.*
* A vulnerability was reported on Twitter 91 days ago, but the project has not
  been updated. *Note that we'd strongly encourage the submitter to disclose that
  vulnerability to the project maintainer.*
* Reviewer describes that if a particular configuration setting is used
  incorrectly, it could open up the user to attack. For example, "Web Server X,
  by default, provides an index page at /index. You should turn it off by
  setting `NO_INDEX=1` in your server.conf file".
* Vulnerabilities in transitive dependencies. For example, "Project Foo depends
  on Project Bar, and Project Bar is vulnerable to CVE-2021-123456."

#### Unacceptable Submissions

* Reviewer found a vulnerability but did not disclose it to the maintainer.
* A vulnerability was reported on Twitter 30 days ago and the project has not
  released a fix yet.

This page cannot account for all possible scenarios; therefore we encourage you to seek
guidance by opening an issue (please do not provide specifics), and a maintainer will
advise on the most appropriate course.