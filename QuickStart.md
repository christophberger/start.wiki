Quick Start
===========

Import _start_
--------------

```go
import (
    "github.com/christophberger/start"
)
```

Define a flag
-------------

_start_ imports [pflag](https://github.com/ogier/pflag), so you can start right away setting up your POSIX compliant flags:

```go
var ip *int = flag.Int("repeat", "r", 1, "Define how often the message gets printed.")
```

Define a command
----------------

```go
start.Add(&start.Command{
		Name:  "echo",
		Short: "Print a message.",
		Long:  "Prints its arguments as a message to stdout.",
		Flags: []string{"repeat"},
		Cmd:   echo
})

func echo(cmd *start.Command) error {
    args := "no args."
    if len(cmd.Args) > 0 {
        args = cmd.Args
    }
    for ( i := 0; i < *ip; i++) {
        stdio.Println(args)
    }
}
```

Optionally create a config file
-------------------------------

&lt;application&gt;.toml
```toml
repeat = 2
```

Optionally set an environment variable
--------------------------------------

```bash
bash$ export <application>_repeat=3
```


...and go!
---------------

```go
start.Up()
```
