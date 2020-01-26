install & configuration
```bash
npm install
node wstunnel-httpserver.js
```
using pm2(optional)
```
npm install pm2 -g
pm2 wstunnel-httpserver.js
```
Server requires no configuration except ⬇️
```javascript
 myroute = [ 
            {'dial' : 'myname', 
             'bound' : 'tcp://localhost:22' 
            }
        ];
```
⬆️an example: use prefab://myname instead of tcp://localhsot:22 to hide your destination

LocalListener -- prototype proxy client
forward tcp://localhost:5000 to tcp://remote:5004 via ws://localhost:5001

```javascript
var patch = [
    {port:5000,dest:'tcp://remote:5004',remote:'ws://localhost:5001'},
];
```