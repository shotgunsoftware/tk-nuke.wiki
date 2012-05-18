
The Nuke engine `sg_nuke` contains a standard platform for integrating Tank Apps into Nuke.
The Nuke Engine is light weight and straight forward and provides the following functionality:

* It creates a **Tank Menu** in Nuke on which various items are displayed
    * Some information about the current context (e.g. Lighting, Shot ABC)
    * All the menu items that all registered apps have requested
    * Link to this documentation, itemized
    
* The engine also hooks up with the standard Nuke logging and debug, info, warning and error 
  messages can be seen in the Nuke command window.
    
    
### Choosing the environment

Like all engines, a hook that figures out what environment to use will need to be created.
Basically, when Tank starts up the engine, it will determine the current Context, pass this context
to the environment hook. The hook then needs to return the name of the environment to use, or `None`
if there is no relevant environment (for example if you have opened a file in your home folder).

This means that it is possible to have different environment for example for asset workflows and 
shot workflows. 

### Apps with custom gizmos

The Nuke engine makes it easy to handle custom gizmos. If you are writing an app which uses 
custom gizmos, you can just drop them into a folder called **gizmos** and the nuke engine
will automatically add that location to the nuke path:

<center>
![Nuke Queue](images/gizmo.png) 
</center>

You can then easily access your gizmo via the create node functionality:

* `nuke.createNode("WriteTank")`


### Queue Implementation

The Nuke Engine implements the Engine Queue interface using the standard Nuke progress report
toolbar. If you have code that is processing slowly, it probably make sense to wrap it via the
queue in order to enhance the user experience.

The following code illustrates how the queue can be used:

    :::python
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

This would result in the following output in Nuke:

<center>
![Nuke Queue](images/queue.png) 
</center>

### Manually Starting the Tank Engine

If you launch Nuke from Shotgun, the launcher app will take care of starting the engine for you.
Everything will be automatic, and when Nuke has started you see the Tank menu appear with 
all Tank's engines and apps.

This is convenient, however there may be cases where it is not desirable to start Nuke using the 
Shotgun Launcher app. In that case, you can easily start up the Tank Nuke engine yourself.
Below is some sample code showing how to start up the Tank engine:

    :::python
    # first, ensure that the tank core API is in your PYTHONPATH
    import tank
     
    # first create a Context object. This will tell Tank what we are 
    # currently working on. You can either pick up the context from a
    # Shotgun task id or from a path on Disk
    ctx = tank.system.Context.from_engine(project_root, "Task", current_task_id)
    # or alternatively
    ctx = tank.system.Context.from_path(some_path)
    
    # now we start the engine
    # the engine name in our case is "sg_nuke"
    # (the name of this engine)
    tank.system.start_engine("sg_nuke", ctx)
    
For more info about the context, see the API documentation.
