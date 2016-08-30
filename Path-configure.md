![Chrome browser backdoor](http://img15.hostingpics.net/pics/394637logoback.png)

# installation script

You can configure the backdoor with python script

1) ```python chromebackdoor.py```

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