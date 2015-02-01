Chrome page to maybe get you started. It lists requests and keeps count on chrome loads.

   
    local requests = {}
    
    webview.init_funcs.wip_signals = function (view, w)
       view:add_signal("resource-request-starting", 
           function (v, _uri) 
              -- here `v.uri` is the current particular, and `uri` external resource.
              -- Returning false stops it.
              table.insert(requests, {vuri=v.uri, uri=_uri})
              return true
           end)
    end
    
    
    local lousy = require("lousy")
    local chrome = require("chrome")
    
    local stylesheet = [==[
    ]==]
    
    local html = [==[
    <!doctype html>
    <html>
    <head>
        <meta charset="utf-8">
        <title>{%title}</title>
        <style type="text/css">
            {%stylesheet}
        </style>
    </head>
    <body>
    <button onclick=reset()>Reset</button>
    </span> count: <span id="chrome_ran_cnt"></span></p>
    {%list}
    </body>
    </html>
    ]==]
    
    local js = [==[
    document.getElementById("chrome_ran_cnt").innerText = {%chromeRanCnt};
    ]==]
    
    chrome_name = "wip"
    chrome_uri = string.format("luakit://%s/", chrome_name)
    
    local chrome_ran_cnt = 0
    
    -- Functions that are also callable from javascript go here.
    export_funcs = {
       reset = function() requests = {} end
       -- TODO
    }
    
    chrome.add(chrome_name, function (view, meta)
        local list_str = "<table>"
        for _, r in pairs(requests) do
           list_str = string.format("%s<tr><td>%s</td><td>%s</td></tr>",
                                    list_str, r.vuri, r.uri)
        end
        list_str = list_str .. "</table>"
        
        local html = string.gsub(html, "{%%(%w+)}",
                                 { stylesheet = stylesheet, title=chrome_name, list=list_str})
        view:load_string(html, chrome_uri)
        
        function on_first_visual(_, status)
           print(status, view.uri. chrome_uri)
            -- Wait for new page to be created
            if status ~= "first-visual" then return end
    
            for name, func in pairs(export_funcs) do
                view:register_function(name, func)
            end
    
            -- Hack to run-once
            view:remove_signal("load-status", on_first_visual)
    
            -- Double check that we are where we should be
            if view.uri ~= chrome_uri then return end
    
            chrome_ran_cnt = chrome_ran_cnt + 1
            local run_js = string.gsub(js, "{%%(%w+)}", { chromeRanCnt=chrome_ran_cnt })
            local _, err = view:eval_js(run_js, { no_return = true })
            assert(not err, err)
        end
    
        view:add_signal("load-status", on_first_visual)
    end)
    
    local cmd = lousy.bind.cmd
    add_cmds({
        cmd(chrome_name, "Open simple chrome page.",
            function (w)  w:new_tab(chrome_uri) end),
        cmd(string.format("%s_reset", chrome_name), "Reset list",
            function (w) requests = {}  end),
             })
