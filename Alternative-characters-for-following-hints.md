Open `follow.lua` and change function `numbers` at `label_styles`:

     numbers = function ()
           -- "0123456789" changed to "ghfjrudkslawoitybn"
           return function (size) return charset("ghfjrudkslawoitybn", size) end
       end,

You can also change the style of the hints at `#luakit_follow_overlay .hint_overlay` and style of pop-up characters at `#luakit_follow_overlay .hint_label`.