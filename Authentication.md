# Authentication

GitHub allows up to 60 requests per hour, unauthenticated, for a given IP address.  In all but the most extreme usage scenarios you would have a difficult time exceeding that rate limit with Lala alone.

## Seeing Your Rate Limit

To see your rate limit for the current configuration of Lala:

```sh
# Check your rate limit
lala limit
```

## Authenticating With GitHub API

If the rate limit is not enough, or you just want to authenticate anyways:

```sh
# Check your authenticated limit
lala -u <username> -p <password> limit

# Look at the template list
lala -u <username> -p <password> list

# Create a .gitignore file containing ignore patterns for Visual Studio and node projects
lala -u <username> -p <password> visualstudio node > .gitignore
```