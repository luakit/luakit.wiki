Progress Indicator[¶](#Progress-Indicator)
==========================================

Progressbar[¶](#Progressbar)
----------------------------

Some people prefer a more visual representation of the page loading
status to simple numbers, i.e. some kind of bar instead of just xx%.

In *window.lua*, the default progress visualization looks like this:  

        update_progress = function (w, view, p)
            if not view then view = w:get_current() end
            if not p then p = view:get_prop("progress") end
            local loaded = w.sbar.l.loaded
            if not view:loading() or p == 1 then
                loaded:hide()
            else
                loaded:show()
                local text = string.format("(%d%%)", p * 100)
                if loaded.text ~= text then loaded.text = text end
            end
        end,

to have some kind of progressbar, you have to make some changes, for
example add the following to your *rc.lua* to override the default
*update\_progress* window function:  

    window.methods.update_progress = function (w, view, p)
        if not view then view = w:get_current() end
        if not p then p = view:get_prop("progress") end
        local loaded = w.sbar.l.loaded
        if not view:loading() or p == 1 then
            loaded:hide()
        else
            loaded:show()
            local pbar = {"-","-","-","-","-","-","-","-","-","-"}
            for i=1,math.floor((p*10)) do pbar[i] ="█" end
            local text = string.format("(%d%% %s)", p * 100, table.concat(pbar,""))
            if loaded.text ~= text then loaded.text = text end
        end
    end

This gives you a progress indicator which looks like this (63%
██████----), thus every 10% loaded, the progressbar gains one piece.

Progress indicator[¶](#Progress-indicator)
------------------------------------------

Again in *rc.lua*, we override the default *update\_progress* function
with something like:  

    window.methods.update_progress = function (w, view, p)
        if not view then view = w:get_current() end
        if not p then p = view:get_prop("progress") end
        local loaded = w.sbar.l.loaded
        if not view:loading() or p == 1 then
            loaded:hide()
        else
            loaded:show()
            local pbar2 = {"▁","▂","▃","▄","▅","▆","▇","█"}
            local pchar = pbar2[(math.floor(p*100)%#pbar2)+1]
            local text = string.format("(%d%% %s)", p * 100, pchar)
            if loaded.text ~= text then loaded.text = text end
        end
    end

  
to get a one character wide loading animation, in this case a filling
bar.
