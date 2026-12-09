# build-notify-slack-action

This simple action notifies Slack of the build status.

# Usage

See [action.yml](action.yml)

```yaml
steps:
- uses: Bandwidth/build-notify-slack-action@v2
  with:
    job-status: ${{ job.status }}
    slack-bot-token: ${{ secrets.SLACK_BOT_TOKEN }}
    slack-channel: ${{ secrets.SLACK_CHANNEL }}
```

# Development

The action runs on the `node24` runtime and its production dependencies are committed in `node_modules/`.
After changing dependencies, regenerate the committed tree and commit the result:

```sh
rm -rf node_modules
npm install --omit=dev --ignore-scripts --lockfile-version 1
git add -f node_modules ':!node_modules/.package-lock.json'
```
