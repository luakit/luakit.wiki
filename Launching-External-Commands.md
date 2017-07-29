***
# **_This wiki is currently out of date! (Issue #372)_**
***

# Launching External Commands

## Synopsis

### Synchronous command execution

    exit_code, stdout, stderr = luakit.spawn_sync(command)

`luakit.spawn_sync(..)` executes a command synchronously. It returns the tuple
(exit_code, standard_output, standard_error).

### Asynchronous command execution (with optional callbacks)

    luakit.spawn(command [,callback_function])

`luakit.spawn(..)` executes a command asynchronously. It is unable to retrieve
any information from the spawned process, like exit status or standard output
however you are able to register a custom callback function to be called when
the spawned process exits.

## Command argument syntax

The spawn command is parsed with shell-like parser. For example:

    luakit.spawn('dd if=/dev/random of=/dev/mem')

Will execute:

    arg[0]="dd"
    arg[1]="if=/dev/random"
    arg[2]="of=/dev/mem"

While

    luakit.spawn('rm -rf /etc/* "$(find /var/lib)"')

Will execute:

    arg[0]="rm"
    arg[1]="-rf"
    arg[2]="/etc/*"
    arg[3]="$(find /var/lib)"

So it understands (double)quotes, but no shell substitution is performed. See
the glib
[g_shell_parse_argv()](http://developer.gnome.org/glib/stable/glib-Shell-related-Utilities.html#g-shell-parse-argv)
documentation for more details.

## Return values

`luakit.spawn()` does not return anything.

`luakit.spawn_sync()` returns the tuple (`exit_status`, `stdout`, `stderr`).

* `exit_status` is an integer containing exit status of the command
* `stdout` is a string containing all data that command printed on standard
  output
* `stderr` is a string containing all data that command printed on standard
  error

## Asynchronous Callback Example

    local editor = "gvim"
    local filename = "config"

    function editor_callback(exit_reason, exit_status)
        if exit_reason == "exit" then
            print(string.format("Contents of %q:", filename))
            for line in io.lines(filename) do
                print(line)
            end
        else
            print("Editor exited with status: " .. exit_status)
        end
    end

    luakit.spawn(string.format("%s %q", editor, filename), editor_callback)

<!--
vim: et:sw=4:ts=8:sts=4:tw=79
-->
