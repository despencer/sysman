# Midnight Commander

If shift-arrow combinations do not work in Midnight Commander, first check the escape sequence in console window using `showkey -a` or `cat -v`

You should get something like this: `^[1\;2D`. But if you get simple `^[1\;`, it means that kernel filter out key modifiers. It could be fixed
by writing custom map file (e.g. in `/usr/share/kbd/keymaps/mc-fix.map`:

```
include "/usr/share/kbd/keymaps/i386/qwerty/us.map.gz"

# Control-Insert
control keycode 82 = F100
control keycode 110 = F100
string F100 = "\033[2;5~"

# Shift-Insert
shift keycode 82 = F101
shift keycode 110 = F101
string F101 = "\033[2;2~"

# Control-Del
control keycode 83 = F102
control keycode 111 = F102
string F102 = "\033[3;5~"

# Shift-Home
shift keycode 71 = F105
string F105 = "\033[1;2H"

# Shift-End
shift keycode 79 = F106
string F106 = "\033[1;2F"

# Control-Home
control keycode 71 = F107
string F107 = "\033[1;5H"

# Control-End
control keycode 79 = F108
string F108 = "\033[1;5F"
```

The new keycode map can be immediatedly checked by `sudo loadkeys /usr/share/kbd/keymaps/mc-fix.map`.

If it works, append file `/etc/vconsole.conf` with `KEYMAP=/usr/share/kbd/keymaps/mc-fix.map`, try it by `sudo systemctl restart systemd-vconsole-setup.service`.


Then in a file ```/usr/share/mc/mc.lib``` in a section ```[terminal:console]``` you can add

```
shift-right=\\e[1\;2C
shift-left=\\e[1\;2D
shift-up=\\e[1\;2A
shift-down=\\e[1\;2B
ctrl-right=\\e[1\;5C
ctrl-left=\\e[1\;5D
ctrl-insert=\\e[2\;5~
shift-insert=\\e[2\;2~
ctrl-delete=\\e[3;\5~
ctrl-end=\\e[1\;5F
ctrl-home=\\e[1\;5H
shift-end=\\e[1\;2F
shift-home=\\e[1\;2H
```
