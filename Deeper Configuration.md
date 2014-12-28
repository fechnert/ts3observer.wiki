# About Deeper configuration

To explain how some parts of the configuration works, we added some fully-config styled wiki about every part

# Actions

This example is not runnable. You can't (currently) set multiple actions for one Feature, but to reduce lines, it's done here.

We will show all actions with needed parameters and explanation

```yaml
Feature:
  enable: True
  execute:
    s_delay: 10       # Add a 10 second delay for action

    # Kick action
    action: kick
    reasonid: 4       # Kick from channel
              5       # Kick from server
    reason: "Kicked"  # Message send to client if kicked
    
```