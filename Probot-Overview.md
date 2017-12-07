# PROBOT OVERVIEW

[Probot Overview Zoom](https://user-images.githubusercontent.com/27026447/32901443-0bfc844e-caad-11e7-82b2-b48f78c90cfc.png)

![2017_1116_probot](https://user-images.githubusercontent.com/27026447/32901443-0bfc844e-caad-11e7-82b2-b48f78c90cfc.png)


## Useful Links
[Probot Docs](https://probot.github.io/docs/)

[github Webhooks](https://developer.github.com/webhooks/)

[Probot Repo](https://github.com/probot/probot)

## probot-greenkeeper Algorithm

1. Event: issue_comment.edited
 
1. if (the issue is: an open pull request by the greenkeeper bot)
 
1. if (greenkeeper bot has valid permissions for this repo)
 
1. Get the pull_requests data with the method: getAll()
 
1. Extract the statuses_url from pull_requests.data[0]
 
1. "fetch" the url and loop through the json Array
 
1. if ("The Travis CI build passed") passCount++
 
1. if (passCount is valid)

   merge the issue onto master

1. [NodeJS wrapper for the GitHub API](https://octokit.github.io/node-github)

