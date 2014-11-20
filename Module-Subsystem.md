### Basics

Modules are a instance of special classes capable of saving state, being configured and interacting via the [[Event Subsystem]] (just another module) or via interfaces.

### How to Implement a Module

You must create a class inheriting from BaseModule and register a friendly name with the configuration system.

You can override the following methods, which will be called by the container:
- init(config)
- restore(state)
- status() > Status
- tick(time) - move the internal clock forward, indicating no new data
- snapshot() > State
- stop()

Next you might want to inherit from some interfaces, which are just normal classes.

### API

- register(module-class, friendly-name)
- require(class) > returns the module implementing this interface (or fail)
- lookup(class) > returns a list of modules implementing this interface
