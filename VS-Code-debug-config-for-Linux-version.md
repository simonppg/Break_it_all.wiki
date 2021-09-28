This needs some improvements, some variables are not displayed and this don't recompile.

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Debug",
            "type": "gdb",
            "request": "launch",
            "target": "./linux-build/app/src/main/cpp/linuxLauncher",
            "cwd": "${workspaceRoot}"
        }
    ]
}
```