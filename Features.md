# glm-client features
## Auto login and auto fill
### Configuration option
In the configuration [section](https://github.com/WebGL-Map/glm-client/wiki/Configuration) you can specify the three options `autoLogin`, `autoLoginAddress`, and `autoLoginPort` to enable auto login. These options will make the client attempt to auto login to a valid GLM ready server.

### URL
By default the URL auto login and auto fill option is enabled and the only way to disable it is to enable the config auto login option.<br/>
**Options:**
* `ip`: The ip or host name address of a server.
* `port`: The port of the server.
* `auto`: Should the map auto login or just auto fill. True for login false for fill.
**Examples:**
* Fill: `https://example.com?ip=map.reallifegames.net&port=443&auto=false`
* Login: `https://example.com?ip=map.reallifegames.net&port=443&auto=true` or `https://example.com?ip=map.reallifegames.net&port=443`