# Introduction

# Plugins

## Plugin Life cycle

Once the plugin has been loaded, it can be in one of the following states:

* **`STATE_UNINSTALLED`**
* **`STATE_INSTALLED`**
* **`STATE_ACTIVE`**
* **`STATE_DEACTIVATED`**
* **`STATE_DISPOSED`**

Refer to the following state diagram for an overview of the full lifecycle of a **Plugin**:

![](https://raw.githubusercontent.com/smokorg/nano-platform/master/docs/specs/diagrams/plugin-state-dg.png)

### Initial state

Each plugin starts with a creation of `PluginContainer`. A `PluginContainer` is a container and a wrapper around a Plugin and it is a primary representation of a plugin in the `Platform`.

A `PluginContainer` holds references to the `PluginResource` (an abstraction for easy access to the plugin bundled resources), to the plugin hook objects (as exposed by the **Plugin Manifest**), and to a list of the exports and dependencies for this plugin (as exposed by the **Plugin Manifest**).

Once a `PluginResource` is created, and thus the initial structure of the plugin bundle has been confirmed to be valid, a Plugin will be put in the **`STATE_UNINSTALLED`** state.


 

# Resources

Resource Loader object protocol:

```python

class ResourceLoader:

    def load(self, str_id, *args, **kwargs):
       # perform the lookup and load here

```

## Protocols and protocol handlers
### Protocol Hanlders
### Supported protocols


# Storage

# Service Locator

# Platform API
