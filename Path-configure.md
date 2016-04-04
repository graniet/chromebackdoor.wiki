![Chrome browser backdoor](http://img15.hostingpics.net/pics/394637logoback.png)

# installation script

**location :** install/install.py

You can configure the backdoor with python script

1) ```python install.py install```

2) ```ChromeBackdoor > Panel url without web/?```

+ ***Exemple :*** localhost:8888/taff/private/chromebackdoor-master/

3) ```ChromeBackdoor > Relais dir?```
+ ***Exemple :*** relais folder 

4) Confirm all url with ```[Y/n]```

5) ChromeBackdoor successfully configured!


# Manual configure

Edit all pages below 

+ server/js/check.js

```JavaScript
    var server_web = "add panel url"
    var lock_page = "add relais lock page"
    var gate_page = "add relais gate"
```


+ relais/index.php

```Php
$domain = "add domain exemple : http://localhost:8888/taff/private/newbackdoor/";
```

+ relais/show_script.php

```Php
$domain = "add domain exemple : http://localhost:8888/taff/private/newbackdoor/";
```

+ web/show.php


```JavaScript
    var server_web = "add panel url"
    var gate_page = "add web gate"
```