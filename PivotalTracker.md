
The Pivotal Tracker
[API]( https://www.pivotaltracker.com/help/api/rest/v5 ) page
describes the curl commands you can use.
The API token in the profile page will be cached in a
config file and used in all the curl commands.

Example commands:

```bash
curl --header "X-TrackerToken:$TOKEN" \
     "https://www.pivotaltracker.com/services/v5/projects"
```

Use `jq .` as a formatter for the JSON output.

----

Possible commands for `pt` tool:

```bash
$ pt projects    # list projects
$ pt project     # list projects?
$ pt project ddd # info about project id ddd
```

I want this to list stories for the current project
when no project id provided

```bash
$ pt stories <project-id>
```

```bash
$ pt tasks <story-id>
```

<!-- vim: set autoindent expandtab sw=4 syntax=markdown: -->
