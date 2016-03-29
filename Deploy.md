## Deploy

1. In project directory `bundle exec ebd setup`

2. For Slack notifications: `export SLACK_WEBHOOK=https://hooks.slack.com/services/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`

3. `DOCKER_REPO=deseretbook/ldsliving bundle exec ebd deploy -v VERSION -b` (replace VERSION with something else)