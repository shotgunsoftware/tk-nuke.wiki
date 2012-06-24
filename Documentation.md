
The Nuke engine contains a standard platform for integrating Tank Apps into Nuke.
It is light weight and straight forward and adds a bunch of new things to Nuke.

It creates a **Tank Menu** in Nuke on which various items are displayed:

<center>
![Tank Menu](images/menu.png) 
</center>

It creates a **Tank Node Menu** in Nuke on which various items are displayed:

<center>
![Tank Menu](images/nodes_menu.png) 
</center>

It adds Tank shortcuts to the file dialogs which makes it easy to jump to various
file system locations:

<center>
![Tank Menu](images/favourites.png) 
</center>

    


# Information for App Developers
    
## Context Tracking

The Nuke Engine will switch context automatically when files are loaded. Whenever a 
file is loaded, the engine will look at the file, try and resolve a context from it. 

## Apps with custom gizmos

The Nuke engine makes it easy to handle custom gizmos. If you are writing an app which uses 
custom gizmos, you can just drop them into a folder called **gizmos** and the nuke engine
will automatically add that location to the nuke path:

<center>
![Nuke Gizmos](images/gizmo.png) 
</center>

You can then easily access your gizmo via the create node functionality:

* `nuke.createNode("WriteTank")`

**Warning!!** Please note that while the use of gizmos may be convenient, it is typically NOT 
the right solution if you want to create nodes that persist in a scene. The reason for this is
because as soon as you have put a gizmo in the scene, you have introduced a dependency between
that scene and the gizmo code. Not only will you need to load Tank every time you load the scene,
but you also need to carefully manage your code so that any updates to the code does not break
old gizmos being used in scenes.

## Apps Creating Nodes

Apps that create custom nuke nodes need to be carefully crafted. We recommend not using gizmos
since these require a dependency between the scene and the gizmo code. Instead, save your custom 
nodes as a nuke file and import them into the scene:

```python
    group_node_script = os.path.join(self.disk_location, "resources", "my_group_node.nk")
    group_node = nuke.nodePaste(group_node_script)
```

Any code calling the node from within the app can just use the instance returned.

Any code needing to call the app from inside the group should do so carefully so that the code
is backwards compatible. We recommend the following approach:

At app startup, register app handle as part of the nuke namespace:

```python
    def init_app(self):

        nuke.tk_nuke_nameofmyapp = self
```

If you for example have a button on your group node and want to call some tank app code, 
try to gracefully fail if Tank cannot be found. The below code is code that is associated
with a python button knob that belongs to the group node that the app can create:

```python
# have to gracefully support the case when 
# tank is not in the system at all!
import nuke
try:
  app = nuke.tk_nuke_nameofmyapp
  app.do_something_v1(nuke.thisNode())
except:
  nuke.warning("Could not do XYZ! Most likely Tank is not currently active.")
```

If you make changes to the app behaviour, just keep versioning up the version 
number on the app callback and that way your app code can support both the new
and the old behaviour.


## Queue Implementation

The Nuke Engine implements the Engine Queue interface using the standard Nuke progress report
toolbar. If you have code that is processing slowly, it probably make sense to wrap it via the
queue in order to enhance the user experience.

The following code illustrates how the queue can be used:

```python    
def progress_test(sleep_time, progress_callback):
    # dummy process that sleeps and then reports progress
    for x in range(100):
        time.sleep(sleep_time)
        progress_callback(x)

# put some stuff on the queue
app.engine.add_to_queue("Fast sleeper", progress_test, {"sleep_time": 0.01})
app.engine.add_to_queue("Slow sleeper", progress_test, {"sleep_time": 0.05})
    
# and execute the queue - this call is blocking until the queue is empty
app.engine.execute_queue()    
```

This would result in the following output in Nuke:

<center>
![Nuke Queue](images/queue.png) 
</center>

