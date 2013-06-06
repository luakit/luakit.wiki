Alternative Characters for Following Hints[¶](#Alternative-Characters-for-Following-Hints)
==========================================================================================

The number-keys are very far from the home row, and using them for
following hints can be tiring. Fortunately, it's quite easy to change by
editing lib/follow.lua.

First, add the following (mostly copied from the uzbl follower)
somewhere at the beginning of the follow\_js object:
```lua
      var charset = "jfhgkd";
      var charsetregex = new RegExp("^[" + charset + "]*$");
      function intToLabel(n, length) {
          var label = '';
          do {
              label = charset.charAt(n % charset.length) + label;
              n = Math.floor(n / charset.length);
          } while(n);
          while(label.length < length) label = charset[0] + label;
          return label;
      }
```

In the first line you can set whatever character set you want.

Next, in the reload\_hints function replace the following chunk:

```lua
        var length = array.length;
        var start = length < 10 ? 1 : length < 100 ? 10 : 100;
        var bestposition = 37;

        for (var i=0; i<length; i++) {
          var e = array[i];
          e.overlay.style.backgroundColor = normal_bg;
          if (!e.hint.parentNode  && !e.hint.firstchild) {
            var content = document.createTextNode(start + i);
            e.hint.appendChild(content);
            getHints(e.element).appendChild(e.hint);
          }
          else if (!keep) {
            e.hint.textContent = start + i;
          }
```

with:

```lua
        var length = array.length;
        for(var hintlength = 1; Math.pow(charset.length, hintlength) < length; hintlength++);
        var bestposition = 37;

        for (var i=0; i<length; i++) {
          var e = array[i];
          e.overlay.style.backgroundColor = normal_bg;
          if (!e.hint.parentNode  && !e.hint.firstchild) {
            var content = document.createTextNode(intToLabel(i, hintlength));
            e.hint.appendChild(content);
            getHints(e.element).appendChild(e.hint);
          }
          else if (!keep) {
            e.hint.textContent = intToLabel(i, hintlength);
          }
```

and in the update\_hints function replace:

```lua
        if (input) {
          input = input.toLowerCase();
        }
        for (var i=0; i<active_arr.length; i++) {
          var e = active_arr[i];
          if (parseInt(input) == input) {
            text_content = e.hint.textContent;
            keep = true;
          }
          else {
            text_content = e.element.textContent.toLowerCase();
          }
```

with:

```lua
        if (input) {
          input = input.toLowerCase();
          if (input.match(charsetregex)) {
            keep = true;
          }
        }

        for (var i=0; i<active_arr.length; i++) {
          var e = active_arr[i];
          text_content = e.hint.textContent + " " + e.element.textContent.toLowerCase();
```

Should work.

### Focus Bug[¶](#Focus-Bug)

I am not sure this has anything to do with this patch, but I did notice
that sometimes focus gets lost, so that none of the links are
highlighted. To fix that, near the end of the reload\_hints functions,
just before the line:

       active = array[lastpos];

I added:

        if (!array[lastpos]) lastpos = 0;

Does this loss of focus happen with the vanilla follower as well? If
anyone knows, please let me know.

### Sidenote[¶](#Sidenote)

This patch resolves a small bug (a misbehaviour, really) in the original
follower. To keep the hints in uniform length, which is a good thing,
the original script just starts the count later. So if the hints need to
be three characters long, they start at 100, and all the 99 optional
hints before it are not used. This is not pretty, nor does it keep the
hints as short as possible (91 hints, for example, will require three
character, as 00 - 09 remain unused).

My method determines the required hint length in advance, according to
the number of hints and the number of allowed hint characters, and
"zero" pads them with the appropriate character. So if you set charset
to "0123456789" you will see hints that start with zero.

I think this should be pulled upstream. Should I make a fork of it in
github, or a patch or something?

### In last version
In version 2012.09.13_p1 the way to change characters for following characters is the next. Open `follow.lua` and change function `numbers` at `label_styles`:

     numbers = function ()
           -- "0123456789" changed to "ghfjrudkslawoitybn"
           return function (size) return charset("ghfjrudkslawoitybn", size) end
       end,

Should work.

By the way, style of the link determines at `#luakit_follow_overlay .hint_overlay` and style of pop-up characters -- at `#luakit_follow_overlay .hint_label`.