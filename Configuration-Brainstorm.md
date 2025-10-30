On Weds, Aug 27, @naugtur and @boneskull had a brainstorming session about what a potential LavaMoat config file should look like:

```jsonc
{
  "hints/include":{},
  // node's permissions settings, mostly for FS access
  "node-permissions":{

  },
  "shims": [],

  "scuttling": {
    enable: true,
    exceptions: []
  },

  "exports hardening "
  "policy-override": {
    "hints/include":{"maybe":"here?"},
    "include":["canonical>name"],
    "resources": {
      "name<canonical": "would get good suggestions",
      "canonical>name@3.14": "",
      "canonical>longer>name#anyinfowewant": "",
      "canonical>name": {
        "capabilities": [],
        "extra info on the package here": {stuff}
        "some sort of exports hardening opt-out": "true or string",
        "globals":{
         },
        "packages":{},
        "builtin":{}
      }
      // policy overrides go here
    }
  }
}
```