The `core` branch in Git contains a reduced version of NetLogo from which many features have been removed.

The smaller codebase is easier to build, understand, and modify than the full one. It builds faster and the smaller test suite runs faster.

We hope it will be useful to NetLogo developers, both as a place to learn, and as a more airy and pleasant place to begin work on proposed new features.

The removed features include:

 * most extensions (48a5ce40e2a88dccb322c9bd687a6601a7ea2009)
  * (some remain: `array`, `table`, a few others)
 * applet (f49f557ac7be010fc27c5580a20a79168c292fdd)
 * 3D GUI, 3D view (3a61b49d208592e738ef2b04bdadd2f13cdfc4fc)
  * (headless support for 3D models remains)
 * HubNet (3ed907770b5b6adb816dd40951a7fc73fe5c445e, 618111833c2c72db7b36e5ca9c40d9337c855feb)
 * System Dynamics Modeler (cef7e3090e5874415a8f6c8da327935b13ca1b86)
 * logging (5d5f188ec45821adf10a475fc9d2411cd9e949c8)
 * compatibility with model files saved from old NetLogo versions (294675f291aa26e589aeceb5defebf624c40ce54)
 * Info tab (d8aacd8c647218b3fbfa0aaec10da836b0279489)
 * BehaviorSpace GUI (59516116ae9e2a4395bd00784896b63a8f272dc7)
   * (headless remains though)
 * movie making (124777df463ae3d003eecf40724950d85da2a010)
 * printing (218a4fc1dcf980358e71e34db7aa1ca3a19a086d)
 * turtle and link shape editors (f73771b1ca897ddd4ef16015bac47d593c1c7678)
 * agent monitors (c5dbbc89f42fe9049448a3f5c9b768514f0ee6ed)
 * User Manual and quick help (00cb05ed65c90633d729106212e546f16a9ba32a, 930773ae51b3bad25a1febbd48980df200e77c6c)
 * agent monitors (c5dbbc89f42fe9049448a3f5c9b768514f0ee6ed)
 * world resizer controls (aa5398cc1b0e4586c8c6d6ac8de469b4f194a48d)
 * Zoom menu (3d2f1ff63a08302821ea56ec41799ab3081a89e1)
 * release bundles and installers (7ec5aad146dcddf88a44ad8d2692baa8f26d9787)
 * extensions built against development jar
  * (instead, they build against a released lite jar)
