## Key Changes

WebThings Gateway 2.0 is a major upgrade from 1.0 and 1.x, including the following key changes:
1. [Docker image](https://hub.docker.com/r/webthingsio/gateway) upgraded from a Debian 10 (Buster) to Debian 12 (Bookworm) base
2. Upgraded from Node.js 10 to Node.js 20
3. Upgraded from Python 3.7 to Python 3.11
4. Compliance with the [W3C Web of Things](https://www.w3.org/WoT/) 1.x family of standards, as a replacement for our legacy [Web Thing API](https://webthings.io/api/) (see below)
5. An experimental new new [snap package](https://snapcraft.io/webthings-gateway)
6. The first release not be shipped as a Raspbian-based OS image


### W3C Compliance
As of version 2.0, WebThings Gateway complies with the following standards:

1. [WoT Thing Description 1.1](https://www.w3.org/TR/wot-thing-description11/) replaces our legacy [Web Thing Description](https://webthings.io/api/#web-thing-description) format for describing connected devices in a standardised way
2. [WoT Discovery 1.0](https://www.w3.org/TR/wot-discovery/) [Directory Service API](https://www.w3.org/TR/wot-discovery/#exploration-directory-api) replaces the [Things](https://webthings.io/api/#things-resource) resource of the our legacy [Web Thing REST API](https://webthings.io/api/#web-thing-rest-api)
3. [WoT Profiles 1.0](https://www.w3.org/TR/wot-profile/) (including the [HTTP Basic Profile](https://www.w3.org/TR/wot-profile/#http-basic-profile) and [HTTP SSE Profile](https://www.w3.org/TR/wot-profile/#http-sse-profile)) replaces the rest of our legacy [Web Thing REST API](https://webthings.io/api/#web-thing-rest-api)

Notes:
1. WebThings Gateway 2.0 still uses our legacy [Web Thing WebSocket API](https://webthings.io/api/#web-thing-websocket-api), but that is intended to eventually be replaced by the emerging [Web Thing Protocol](https://w3c.github.io/web-thing-protocol/) standard
2. WebThings Gateway 2.0 still uses our legacy [Web Thing Discovery](https://webthings.io/api/#web-thing-discovery) mechanism using mDNS/DNS-SD, but that is intended to eventually be replaced by the [DNS-based discovery mechanism](https://www.w3.org/TR/wot-discovery/#introduction-dns-sd-sec) from the WoT Discovery specification
3. The [Web Thing adapter add-on](https://github.com/WebThingsIO/thing-url-adapter/) still uses the legacy Web Thing API to *consume* Things, but this intended to eventually be replaced by the new [WoT adapter add-on](https://github.com/WebThingsIO/wot-adapter/) which will use W3C WoT standards
4. The internal WebSocket-based IPC protocol that the gateway uses to communicate with add-ons has not changed, but the format of Thing Descriptions it expects to see has. See the [gateway-addon-ipc-schema](https://github.com/WebThingsIO/gateway-addon-ipc-schema) repo for detailed JSON Schemas for all the IPC messsages.

## Actions to Take

Whilst a lot of these changes are handled or migrated automatically by the gateway, many add-ons will need to be updated to be compatible with WebThings Gateway 2.0 and above. Some steps we recommend you take are to:
1. Test against the 2.0.0 Debian Bookworm-based [Docker image](https://hub.docker.com/r/webthingsio/gateway), which is now the recommended way for users to install WebThings Gateway
    1. See the [Docker README](https://github.com/WebThingsIO/gateway/blob/master/README.docker.md) for more details, e.g. note that some hardware has to be manually exposed to a Docker container by users, which you may want to document.
2. Test against Node.js 20 or Python 3.11
    1. You may need to update some npm packages for your add-on to work well with the latest version of [gateway-addon-node](github.com/WebThingsIO/gateway-addon-node)
3. Update any Thing Description metadata your add-on generates itself to conform with the [W3C WoT Thing Description 1.1](https://www.w3.org/TR/wot-thing-description11/) specification (if the gateway generates your Thing Descriptions for you then this should hopefully already work):
    1. In particular note that most [`links`](https://webthings.io/api/#links-member) from the legacy Web Thing Description have been replaced with [`forms`](https://www.w3.org/TR/wot-thing-description/#form) in the W3C WoT Thing Description
    2. See [[Mozilla W3C Differences]] for a (slightly outdated) comparison between the two. 
4. Optionally, test your add-on with the [snap package](https://snapcraft.io/webthings-gateway) of WebThings Gateway, since some add-ons may break inside [snap confinement](https://snapcraft.io/docs/snap-confinement)


## Backwards Compatibility

For some add-ons it will be possible to be compatible with both WebThings Gateway 1.x and WebThings Gateway 2.0. For others (especially those with binary dependencies) it may be necessary to create separate versions of the add-on.

If you need to release a version of your add-on which works with 2.0 but will no longer work with 1.x, we recommend that you:
1. First release a new version of the add-on which works with 1.x, specifying 1.1.0 as the `strict_max_version`
2. Then release an updated version of the add-on which works with 2.0, and set 2.0.0 as the `strict_min_version`
3. You can then include both releases in the add-on list so that users of gateway 1.x can continue to use your addon (see [virtual-things-adapter.json](https://github.com/WebThingsIO/addon-list/blob/master/addons/virtual-things-adapter.json) and [zigbee-adapter.json](https://github.com/WebThingsIO/addon-list/blob/master/addons/zigbee-adapter.json) for examples)

We will continue to update this wiki page with any other advice.

Thank you for being an add-on developer!
