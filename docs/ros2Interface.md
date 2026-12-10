# ROS2 Interface

The ROS 2 Interface is part of the [CoppeliaSim API framework](apisOverview.md). It duplicates the C++ ROS 2 API with a good fidelity. This makes it the ideal choice for very flexible communication via ROS2. You can recognize ROS2 Interface API functions from the *simROS2*- prefix.

ROS2 is a distributed pseudo operating system allowing for easy management and communication between multiple computers connected in a network. Please refer to the [official ROS2 documentation](https://index.ros.org/doc/ros2/) for details about ROS2.

CoppeliaSim can act as a ROS2 node that other nodes can communicate with via services, topics and actions.

The ROS2 Interface functionality in CoppeliaSim is enabled via a plugin: *[libsimROS2](https://github.com/CoppeliaRobotics/simROS).\**. The plugin can easily be adapted to your own needs. The plugin is loaded with:

```lua
import 'sim-2'
import 'simROS2'
```

Make sure to inspect CoppeliaSim's console window or terminal for details on plugin load operations.

Following is an example of a [vision sensor](visionSensors.md) ROS2 publisher:

```lua
import 'sim-2'
import 'simROS2'

function sysCall_init()
    visionSensor = sim.self:getObject('/Vision_sensor')

    -- Enable an image publisher:
    pub = simROS2.createPublisher('/image', 'sensor_msgs/msg/Image')
    simROS2.publisherTreatUInt8ArrayAsString(pub)
end

function sysCall_sensing()
    -- Publish the image of the vision sensor:
    local img = visionSensor.image
    local resolution = visionSensor.resolution
    local data = {}
    data.header = {stamp = simROS2.getTime(), frame_id = 'a'}
    data.height = resolution[2]
    data.width = resolution[1]
    data.encoding = 'rgb8'
    data.is_bigendian = 1
    data.step = resolution[1] * 3
    data.data = img
    simROS2.publish(pub, data)
end

function sysCall_cleanup()
    simROS2.shutdownPublisher(pub)
end
```

Following is the subscriber pendant:

```lua
import 'sim-2'
import 'simROS2'

function sysCall_init()
    -- Enable an image subscriber:
    sub = simROS2.createSubscription('/image', 'sensor_msgs/msg/Image', 'image_callback')
    simROS2.subscriptionTreatUInt8ArrayAsString(sub)
end

function image_callback(msg)
    -- Here we have received an image
end

function sysCall_cleanup()
    simROS2.shutdownSubscription(sub)
end
```

Have a look at the following simulation scenes/models for a quick start with the ROS2 Interface:

- *scenes/messaging/ros2InterfaceTopicPublisherAndSubscriber.ttt*
- *scenes/messaging/controlTypeExamples/controlledViaRos2.ttt*
- *models/tools/ros2Interface helper tool.ttm* (model allowing you to operate CoppeliaSim in [stepping mode](simulation.md#stepped), e.g. to manually step the simulation)

Have a look at the [ROS tutorial](rosTutorial.md) and the [external controller tutorial](externalControllerTutorial.md).
