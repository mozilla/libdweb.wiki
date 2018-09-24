# Webextensions Service Discovery API Proposal

* Dietrich Ayala (dietrich / dietrich@mozilla.com)
* Irakli Gozalishvili (gozala / irakli@mozilla.com)

## Background

The Service Discovery API provides a DNS-based API for broadcasting and discovering services on the local network per [rfc6763](https://tools.ietf.org/html/rfc6763).

* What is mdns and dns-sd?

Local network service discovery is a 

* Current implementation in m-c, bug #s, desktop and Android

* Current uses at Mozilla: use in Mozilla IoT

* This document is a proposal for offering a similar API for webextensions.

## History

* Historic uses: presentation api, flyweb


## Proposal

This section details a proposed webextensions API for Service Discovery.

### Permissions

As with most existing webextension APIs, this API will have a new top-level permission, “service-discovery”.

That is, the functions outlined below will not appear in an extension’s browser namespace unless the “service-discovery” permission is included in the extension manifest.

In this way, a user who installs an extension that uses this API can be offered a prompt (either at install time or at use time, see https://github.com/mozilla/addons/issues/51 for that debate) with a message such as:

“This extension may share your IP address with and/or connect to other computers on the local network, do you want to proceed?”

Using this permission to get access to this API is a good start, but the permissions system should ideally be much more fine-grained.

Two parts
* sharing own services
* discovering other services

Not part of this api:
* allowing connections to own services: tcp listening socket

* making connection to other computers' services: network request permissions: tcp client socket, request api, etc

* show examples of service broadcast

* show examples of program flows


### LoginInfo objects

The underlying XPCOM interface that represents an individual entry in the login/password database is nsILoginInfo.  Native nsLoginInfo instances will of course not be exposed directly to extensions, but these objects are accurately represented by simple javascript objects with the following properties, each of which is of type string (or null if not applicable):

Field name | Description
--- | ---
field | description

### API methods

The methods provided by this API will be in the browser.serviceDiscovery namespace.  Note that, unlike nearly all other existing webextensions interfaces, this is a brand-new interface, so there is no need to includes these methods in the chrome namespace for compatibility.

The methods under browser.serviceDiscovery are:

Method Name | Description
--- | ---
`announce(options)` | Announce a service that others on the network can discover. The `options` object has the following properties.
`discover(options)` | Discover services that have been announced on the local
subnet. The `options` object has two properties, `type` and `protocol`. The `type` property is a string to specify which types of services the caller wants to know about. The `protocol` property is to specify which type of protocols the caller wants, and supports only two values, either `tcp` or `udp`. Both properties are required.

