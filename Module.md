![Chrome browser backdoor](http://img15.hostingpics.net/pics/394637logoback.png)

# How create module?

On chromebackdoor you can create you personnal payload / modules

**1)** create folder on modules/plugins

``` mkdir ``` :)

**2)** create file with same name & .chromebackdoor extension

+ **Exemple:** simple.chromebackdoor

**3)** balise listing

+ Title : ``` %title% ```

+ Content : ``` %content% ```

+ option : ``` %option% ```

**4)** Module exemple : 

```JavaScript
%title%Exemple module%title%

%content%
var exemple = "Hey i'm backdoored!"
console.log(exemple);
%content%

%option%Options exemple!%option%
```

**5)** Inject module

Module injector location : python/ModuleInject/Module.py

start module injector on : 

``` Usage: Module.py modulename backdoorpath ```

6) Good hacking ! :+1: 

_You can write only in JavaScript !_