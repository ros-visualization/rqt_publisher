rqt_publisher
=============

``rqt_publisher`` publishes messages on ROS 2 topics from a window, once or at a fixed rate.
Each field of the message is a Python expression: a constant, or a value computed at each message, like ``sin(i / 10.0)`` or ``now()``.
It is an `rqt <https://docs.ros.org/en/rolling/p/rqt/>`_ plugin: it runs in its own window, or inside ``rqt`` next to other plugins.

.. code-block:: console

   $ sudo apt install ros-rolling-rqt-publisher
   $ ros2 run rqt_publisher rqt_publisher

.. image:: images/rqt_publisher.png
   :alt: rqt_publisher publishing geometry_msgs/msg/Twist messages on /turtle1/cmd_vel at 10 Hz
   :width: 700

Follow :doc:`tutorials` to drive a turtlesim turtle step by step.

.. toctree::
   :maxdepth: 2

   self
   tutorials
   Package information </standards>

1. Running it
-------------

* ``ros2 run rqt_publisher rqt_publisher`` opens ``rqt_publisher`` in its own window.
* ``rqt -s rqt_publisher`` does the same, from ``rqt``.
* ``rqt`` opens ``rqt``: add ``rqt_publisher`` from ``Plugins > Topics > Message Publisher``.

2. Adding a publisher
---------------------

The top row of the window adds a publisher:

* ``Topic``: the name of the topic. The list has the topics that exist; a new name can be typed too.
  A name without a leading ``/`` is relative to the namespace of ``rqt_publisher`` (but see :ref:`Known issues`).
* ``Type``: the message type, like ``geometry_msgs/msg/Twist``. The list has all the message types that are installed.
  Type a part of the name to filter the list.
* ``Freq.``: the rate, in Hz. 0 publishes only on request.
* The refresh button, on the left, reads the topics and the types again: press it when a topic that started later is missing.
* ``+`` adds the publisher. ``-``, or the ``Del`` key, removes the selected publishers. The broom on the right removes all of them.

Each publisher is a row of the tree, with its fields below it:

* ``topic``: the check box starts and stops publishing at the rate.
* ``type``: the type of the message, and of each field.
* ``rate``: the rate, in Hz. Double click it to change it.
* ``expression``: the value of each field. Double click it to change it.

Right click a publisher for more actions:

* ``Publish Selected Once``: publishes one message now, even when the check box is unchecked.
* ``Remove Selected``: removes the publisher.

A new publisher is not publishing: check its box to start.
The publishers use the reliable and volatile QoS, with a depth of 10.

3. Expressions
--------------

Each field has a Python expression, computed for each message that is published:

* numbers: ``2.0``, ``-1``;
* ``i``: the number of the message, 1 for the first one, then 2, 3...: ``i * 0.1``;
* the functions and constants of the ``math``, ``random`` and ``time`` modules: ``sin(i / 10.0)``, ``pi / 2``, ``random()``, ``time()``;
* ``now()``: the current time, as a ``builtin_interfaces/msg/Time``, for a ``stamp`` field;
* strings: ``'map'``, ``'count %d' % i``;
* booleans: ``True``, ``False``;
* arrays of numbers, with the ``array`` module: ``array('d', [1.0, 2.0, 3.0])`` for ``float64``. A list, like ``[1.0, 2.0, 3.0]``, fails (see :ref:`Known issues`).

Put strings between quotes: text without quotes is computed too, and only used as a string if it is not valid Python.
``hello world`` is published as ``hello world``, but ``map`` as ``<class 'map'>``, the Python function, and ``pi`` as ``3.141592653589793``.

An expression that can't be computed, or has the wrong type, is not used: the field shows it with a comment,
like ``abc # error evaluating as "float"``, and keeps its previous value.

An expression can be set on a message field too, not only on a number or a string: ``now()`` on ``header/stamp`` fills its ``sec`` and ``nanosec``.

4. Saved settings
-----------------

When ``rqt_publisher`` closes, it saves its publishers, with their rates and expressions.
They are restored the next time, unchecked: check them to start publishing again.

.. _Known issues:

5. Known issues
---------------

* Choosing a topic in the list doesn't fill its type in ``Type``: type it, or choose it in the list.
* Text that is a Python name is not published as a string: ``map`` becomes ``<class 'map'>``. Put strings between quotes.
* A relative topic name, in a namespace, misses a ``/``: ``cmd`` in the namespace ``/robot1`` becomes ``/robot1cmd``. Use absolute names.
* ``Expand Selected``, in the menu of a publisher, only opens one level, and prints ``AttributeError: 'QModelIndex' object has no attribute 'child'``.
  Open the fields with the arrows.
* A list on an array of numbers fails with ``# error: array() takes at least 1 argument (0 given)``: use ``array('d', [...])``.
* ``bool`` fields are shown as ``boolean``, and don't get the check box that the code meant for them: type ``True`` or ``False``.
* After a restart, the expressions set on message fields, like ``now()`` on ``stamp``, are still used but not shown.
