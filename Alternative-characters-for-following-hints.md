Add the following code snippet to `config/rc.lua` to change the label character set:

```
require("select").label_maker = function (s)
    return s.sort(s.reverse(s.charset("asdfqwerzxcv")))
end
```