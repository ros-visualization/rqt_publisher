Tutorial
========

This tutorial drives a `turtlesim <https://docs.ros.org/en/rolling/p/turtlesim/>`_ turtle with ``rqt_publisher``:
first in circles, then along a wave computed by an expression, then one step at a time.

.. code-block:: console

   $ sudo apt install ros-rolling-rqt-publisher ros-rolling-turtlesim

Open a new terminal for each command that keeps running, and source ROS 2 in each one.

1. Start turtlesim and rqt_publisher
------------------------------------

.. code-block:: console

   $ ros2 run turtlesim turtlesim_node

.. code-block:: console

   $ ros2 run rqt_publisher rqt_publisher

The list of ``Topic`` has the topics of turtlesim. If they are missing, press the refresh button, on the left of ``Topic``.

2. Add a publisher
------------------

turtlesim moves the turtle with the ``geometry_msgs/msg/Twist`` messages of ``/turtle1/cmd_vel``.

* In ``Topic``, choose ``/turtle1/cmd_vel``.
* In ``Type``, type ``geometry_msgs/msg/Twist``. The type is not filled from the topic (see :ref:`Known issues`).
* In ``Freq.``, type ``10``.
* Click ``+``.

A row ``/turtle1/cmd_vel`` appears, unchecked: it doesn't publish yet.
Click the arrow on its left, then the arrows of ``linear`` and ``angular``, to see the six fields of the message, all at ``0.0``.

3. Drive in circles
-------------------

* Double click the ``expression`` of ``linear`` / ``x``, type ``2.0`` and press ``Enter``.
* Double click the ``expression`` of ``angular`` / ``z``, type ``1.8`` and press ``Enter``.
* Check the box of ``/turtle1/cmd_vel``.

.. image:: images/rqt_publisher.png
   :alt: rqt_publisher publishing geometry_msgs/msg/Twist messages on /turtle1/cmd_vel at 10 Hz
   :width: 700

The turtle drives in circles. The messages arrive at 10 Hz:

.. code-block:: console

   $ ros2 topic hz /turtle1/cmd_vel
   average rate: 10.001
   ...
   $ ros2 topic echo --once /turtle1/cmd_vel
   linear:
     x: 2.0
     y: 0.0
     z: 0.0
   angular:
     x: 0.0
     y: 0.0
     z: 1.8
   ---

4. Compute a value
------------------

Change the ``expression`` of ``angular`` / ``z`` to ``2 * sin(i / 10.0)``.
``i`` counts the messages: the turtle turns left, then right, and draws a wave.

.. image:: images/turtlesim_wave.png
   :alt: The path of the turtle: circles, then a wave
   :width: 400

.. code-block:: console

   $ ros2 topic echo /turtle1/cmd_vel --field angular.z
   -0.317245337609418
   ---
   -0.512799339266036
   ---
   ...

5. Publish one message at a time
--------------------------------

* Double click the ``rate`` of ``/turtle1/cmd_vel``, type ``0`` and press ``Enter``: the turtle stops.
* Right click ``/turtle1/cmd_vel`` and choose ``Publish Selected Once``: the turtle moves for one second, then stops.
  turtlesim stops a turtle that receives no command for one second.

6. Remove the publisher
-----------------------

Select ``/turtle1/cmd_vel`` and click ``-``, or press ``Del``: the publisher is gone.

.. code-block:: console

   $ ros2 topic info /turtle1/cmd_vel
   Type: geometry_msgs/msg/Twist
   Publisher count: 0
   Subscription count: 1
