Usage examples
==============

Inspect the active desktops
---------------------------

Virtual desktop numbers are one-based. ``VirtualDesktop.current()`` returns
the desktop that is currently visible to the user.

.. code-block:: python

   from pyvda import VirtualDesktop, get_virtual_desktops

   desktops = get_virtual_desktops()
   print(f"desktop count: {len(desktops)}")
   print(f"current desktop: {VirtualDesktop.current().number}")

Move a known window without switching desktops
----------------------------------------------

Construct ``AppView`` with an existing Win32 window handle and pass the target
``VirtualDesktop`` to ``move``. Moving the window does not require calling
``VirtualDesktop.go()``.

.. code-block:: python

   from pyvda import AppView, VirtualDesktop

   window_handle = 0x00123456
   window = AppView(hwnd=window_handle)
   window.move(VirtualDesktop(1))
   print(f"window is now on desktop {window.desktop.number}")

Switch desktops explicitly
--------------------------

``go`` changes the desktop visible to the interactive user. Keep this separate
from ``AppView.move`` when background window placement is the goal.

.. code-block:: python

   from pyvda import VirtualDesktop

   VirtualDesktop(2).go()

Pin and unpin a window
----------------------

Pinned windows are visible on every virtual desktop.

.. code-block:: python

   from pyvda import AppView

   window = AppView.current()
   window.pin()
   assert window.is_pinned()
   window.unpin()
