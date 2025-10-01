Example command for applying Arizona Quickstart PR patches to a Quickstart site armed with only the az-digital/az_quickstart PR number and a Pantheon site machine name.

**Note**: This workflow may have issues when the patch you are attempting to apply has updates to composer.json, like new patches for example.

* Replace `<pantheonsitemachinename>` with your site machine name.
* Replace `<pantheonsiteenvironment>` with your site's environment name. (This should always be `dev`)
* Replace `<quickstartprnumber>` with the PR number.

1. Clone the site and navigate to the new site’s directory:

`$(terminus connection:info <pantheonsitemachinename>.<pantheonsiteenvironment> --field=git_command) && cd <pantheonsitemachinename>`

2. Add your PR as a patch instead of changing the entire codebase using the PR #:

`composer config extra.patches.az-digital/az_quickstart --json '{"Quickstart issue #<quickstartprnumber>": "https://patch-diff.githubusercontent.com/raw/az-digital/az_quickstart/pull/<quickstartprnumber>.diff"}'`

3 Use composer update to apply the patch (removes all patched projects including the quickstart codebase):

`composer update -W`

4. Test locally by initializing a copy of this site with Lando:

`lando init --name <pantheonsitemachinename> --source cwd --recipe pantheon`

5. Pull the files and database from your site in pantheon down into your new lando site:

`lando start && lando pull -c none -d live -f live`