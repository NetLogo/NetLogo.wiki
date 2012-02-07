Users often ask if they can have more than one view in their model and show different things, or show the same things differently, in each one.

Hopefully in the future we'll provide this capability directly.  But it is already possible now using HubNet with local clients. It's a bit awkward, but it works.

## How to do it

1. from the Tools menu, open the HubNet Client Editor
1. in the editor, add a view to the client
1. in the Command Center, type `hubnet-reset`
1. in the Hubnet Control Center window, check this checkbox: "Mirror 2D view on clients"
1. in the Command Center, type `__hubnet-create-client`

Now you've got a second view, identical with the main view.  You can make more by running `__hubnet-create-client` more times.

But identical views are no fun.  You want the other views to show something different.  The relevant primitives are:

 * creating, detecting, and removing clients:
  * `__hubnet-create-client`
  * `hubnet-clients-list`
  * `hubnet-kick-client`
  * `hubnet-kick-all-clients`
 * customizing view contents ("client overrides"):
  * `hubnet-send-override`
  * `hubnet-clear-override`
  * `hubnet-clear-overrides`
 * recentering and zooming view ("client perspectives"):
  * `hubnet-send-follow`
  * `hubnet-send-watch`
  * `hubnet-reset-perspective`

It's especially useful to override the turtle and link variable `hidden?`, to make things invisible in one view and visible in another.
