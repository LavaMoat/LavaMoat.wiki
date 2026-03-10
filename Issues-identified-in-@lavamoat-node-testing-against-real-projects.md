## manual test against an example webpack build

### LM sometimes produces policy containing `"a": true, "a.b": true`
 - [ ] we understand why
 - [ ] we have an idea how to fix
 - [ ] wrote a fix

example
```
"ts-loader>webpack>terser-webpack-plugin>terser": {
      "globals": {
        "Buffer": true,
        "atob": true,
        "btoa": true,
        "console.log": true,
        "console.warn": true,
        "process": true,
        "process.argv": true,
        "process.exit": true,
        "process.platform": true,
        "process.stderr.write": true,
        "process.stdin.on": true,
        "process.stdin.resume": true,
        "process.stdin.setEncoding": true,
        "require": true
      },
```

### Endo ignores one type of peer dependency definition
 - [ ] we understand why
 - [ ] we have an idea how to fix
 - [ ] wrote a fix

https://github.com/endojs/endo/issues/3123
 - but we could maybe fix it on our side with a hook?

### Can't handle `../` navigating above the entrypoint/root
 - [ ] we understand why
 - [ ] we have an idea how to fix
 - [ ] wrote a fix

 May not need a fix, but definitely needs better handling - for now the `../` gets removed and the rest of the selector is considered an exit module.


### Policy generation: inspecting modules gets to the end but never finishes (not diagnosed why yet)
 - [ ] we understand why
 - [ ] we have an idea how to fix
 - [ ] wrote a fix

