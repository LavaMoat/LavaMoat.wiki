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



### custom capabilities

```js


// too much preconfiguraation for basic ones
{
  "capabilities": {
    "ownName1": ['@lavamoat/powers/reasonable-process', {opions}]
  },
  "resources": {
    "some>package": {
      "globals": {
        "process": ["ownName1"]
      }
    }
  }
}

// too much guessing
{
  "capabilities": [
    "@lavamoat/powers"
  ],
  "resources": {
    "some>package": {
      "globals": {
        "process": ["reasonable-process"]
      }
    }
  }
}

// not clearly linked
{
  // globally defined capability overrides
  "capabilities": {
        "process": ["'@lavamoat/powers/reasonable-process'", options1]
      },
  "resources": {
    "some>package": {
      // local overrides can be more specific
      "capabilities": {
         "process": ["'@lavamoat/powers/reasonable-process'", options1]
      },
      "globals": {
        "process": true // still needed, but offers the customized capability
      }
    }
  }
}

// install explicitly, use mostly transparently
// need to know what's available from docs
// could point to a custom one only and compose everything else in there
{
  "capabilities": [
    "@lavamoat/powers/reasonable-process",
    "@lavamoat/powers/defineProperty-global",
    "./customcaps/mycapability.js"
  ],
  "resources": {
    "some>package": {
      "globals": {
        "customthing": true,
        "process": true
      }
    },
    "other>package": {
      "globals": {
        "process": ['reasonable-process options', 'go here']
      }
    }
  }
}
  
```