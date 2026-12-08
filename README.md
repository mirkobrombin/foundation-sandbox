# sandbox

Runs a program with a file system of its own, built from host paths step by step, the way
bubblewrap does without privileges: a new user and mount namespace, user and group ids mapped to
themselves, no capabilities and no new privileges for the program.

```
var box = sandbox.New()
box.UnshareIpc()
box.UnshareNet()
box.UnsharePid()
box.Tmpfs("/tmp")
box.Proc("/proc")
box.Dev("/dev")
box.ReadOnlyBind("/usr", "/usr")
box.Symlink("/usr/bin", "/bin")
box.ChangeDirectory("/")
box.EndWithParent()
const status = box.Run("/usr/bin/id", arguments) else why {
    ...
}
```

| Step | bubblewrap option |
| --- | --- |
| `UnshareIpc`, `UnshareNet`, `UnsharePid` | `--unshare-ipc`, `--unshare-net`, `--unshare-pid` |
| `Directory`, `Tmpfs`, `Proc`, `Dev` | `--dir`, `--tmpfs`, `--proc`, `--dev` |
| `Bind`, `ReadOnlyBind`, `ReadOnlyBindIfPresent` | `--bind`, `--ro-bind`, `--ro-bind-try` |
| `Symlink` | `--symlink` |
| `ChangeDirectory` | `--chdir` |
| `SetVariable`, `UnsetVariable`, `ClearEnvironment` | `--setenv`, `--unsetenv`, `--clearenv` |
| `KeepDescriptor` | an inherited descriptor, also one opened close-on-exec |
| `EndWithParent` | `--die-with-parent` |

`Run` returns the exit status of the program, or 128 plus the signal that ended it. With
`UnsharePid` the program runs as process 2 under an init that collects every process of the
sandbox. Without `ChangeDirectory` it starts in `/`. `PWD` is set to the directory it starts in.

Read-only binds keep the mount flags the kernel locks in a user namespace (`nosuid`, `nodev`,
`noexec` and the access time flags), and apply to every mount below the bound path.

## License

MIT OR Apache-2.0.
