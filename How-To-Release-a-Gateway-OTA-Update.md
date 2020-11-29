1. Bump the [semantic version](http://semver.org/) in [`package.json`](https://github.com/WebThingsIO/gateway/blob/master/package.json).
2. Bump the version in [`webthings-gateway.spec`](https://github.com/WebThingsIO/gateway/blob/master/rpm/webthings-gateway.spec).
3. Update the [Debian changelog](https://github.com/WebThingsIO/gateway/blob/master/deb/debian/changelog).
4. Update the `gateway-addon` node dependency in [`package.json`](https://github.com/WebThingsIO/gateway/blob/master/package.json) and regenerate [`package-lock.json`](https://github.com/WebThingsIO/gateway/blob/master/package-lock.json) (e.g. `rm -rf node_modules package-lock.json && npm install`).
5. Update the `gateway_addon` python dependency in [`requirements.txt`](https://github.com/WebThingsIO/gateway/blob/master/requirements.txt).
6. Push the bump to master.
7. Tag the release, e.g. `git tag 1.0.0` and push the tag to GitHub.
8. The CI jobs will take care of most release tasks. Some packages may need to be built manually via `deb/build-deb-manual.sh` and/or `rpm/build-rpm-manual.sh`.
9. Edit the release and add some release notes.
10. Uncheck the prerelease flag on the release when ready.

# What Comes Next
1. Gateway's `cron` runs [tools/check-for-update.js](https://github.com/WebThingsIO/gateway/blob/master/tools/check-for-update.js)
2. This script notices the new release and runs [tools/upgrade.sh](https://github.com/WebThingsIO/gateway/blob/master/tools/upgrade.sh).
3. [tools/upgrade.sh](https://github.com/WebThingsIO/gateway/blob/master/tools/upgrade.sh) performs the upgrade process

# The Upgrade Process
1. Download and verify `gateway-<hash>.tar.gz`
   and `node_modules-<hash>.tar.gz`
4. Copy the current gateway into `/tmp/gateway_new`
5. Extract `gateway-<hash>.tar.gz` into `gateway_new`, overwriting any matching
   files
6. Replace `gateway_new/node_modules` with the new release's `node_modules`
7. Stop `mozilla-iot-gateway.service`
8. Move the current gateway to `gateway_old`
9. Move the new gateway to `gateway`
10. Run `./tools/post-update.sh`
11. Start `mozilla-iot-gateway.service`

# Rolling Back
1. Move the current gateway to `gateway_failed`
2. Move the the `gateway_old` to `gateway`

# Testing an OTA release

See [[Testing prerelease OTA updates]].