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
 
if (greenkeeper bot has valid permissions for this repo)
 
Get the pull_requests data with the method: getAll()
 
Extract the statuses_url from pull_requests.data[0]
 
"fetch" the url and loop through the json Array
 
if ("The Travis CI build passed") passCount++
 
if (passCount is valid)
 
    merge the issue onto master

