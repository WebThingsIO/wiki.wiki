There are two code changes required on your local gateway to test the prerelease OTA update.

Remove `!release.prerelease` from [`src/controllers/updates_controller` (line 96)](https://github.com/WebThingsIO/gateway/blob/0.12.0/src/controllers/updates_controller.js#L96) to make it look like:

```js
    return !release.draft;
```

Remove the same `!release.prerelease` from [`tools/check-for-update.js` (line 17)](https://github.com/WebThingsIO/gateway/blob/0.12.0/tools/check-for-update.js#L17) making it look like:

```js
      return !release.draft;
```

Now run `sudo systemctl restart mozilla-iot-gateway.service` to make sure the code changes are propagated

Finally, visit https://your-gateway.mozilla-iot.org/settings/updates to update your gateway using OTA. Please report any issues you encounter with this process on [GitHub](https://github.com/WebThingsIO/gateway/issues). Note that this process does take around 7-10 minutes to complete depending on your Raspberry Pi's processor power and time it takes to download the update.

## Post-1.0

Starting with version 1.0, users can now set the `updates.allowPrerelease` config flag, either via `~/.webthings/config/local.json` or `config/default.js` in the source. After doing so, restart the gateway to allow updating via the UI. The automatic OTA updater will also pick up prerelease updates after setting this flag.