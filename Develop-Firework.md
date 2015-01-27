## Generic Mac, Linux Development Setup

You can also easily develop on your Mac, Linux machine, or Windows machine.

The generic installation process is:

[Install Meteor](https://www.meteor.com/install)

```
curl https://install.meteor.com/ | sh
```

Clone the repo to your development machine/vm.
Note: Fork then clone if you want to develop your own version

```
git clone git@github.com:JeremyNevill/firework.git
```

Start Meteor:

```
meteor
```

Browse to the Firework dashboard:

```
http://localhost:3000
```

Yup, it's generally that simple.

*** 

## Wed IDE Development Setup

We tend to use Nitrous.io and Cloud9 virtual machines to develop Firework as they provide great web development environments backed by linux servers.
 

### Nitrous.io Web IDE

[![Hack JeremyNevill/firework on Nitrous](https://d3o0mnbgv6k92a.cloudfront.net/assets/hack-l-v1-d464cf470a5da050619f6f247a1017ec.png)](https://www.nitrous.io/hack_button?source=embed&runtime=meteor&repo=JeremyNevill%2Ffirework)

or

Get a [Nitrious.io account](http://nitrous.io)

Setup a Meteor Box, choose Meteor as the template

Clone the repo to your development machine/vm

```
git clone git@github.com:JeremyNevill/firework.git
```
    
Run meteor
```
cd firework
meteor
```

In Nitrous browse to the dev url by clicking on:
* Preview
  * Port 3000

Note: If you may want contribute back fork your own version, then clone from that.


### Cloud9 Web IDE

[Install Meteor](https://www.meteor.com/install)

```
curl https://install.meteor.com/ | sh
```

Start Meteor on special port and ip that Cloud9 use:

```
meteor --port $IP:$PORT
```

Browse to the secure workspace url, click on the link that appears in the green 'Gloud9 Help' box, e.g.
```
https://firework-jeremynevill.c9.io/
```

Note: Official page on [Meteor on Cloud9](https://docs.c9.io/frameworks_meteor.html)

If you suffer from used port issues on c9 then work out whether apache or some other process has hogged port 8080:
```
lsof -i tcp:$PORT

```

and then kill the process.
```
kill -9 $(lsof -i:$PORT -t)
```