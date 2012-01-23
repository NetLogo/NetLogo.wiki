The plugins API is new and totally unofficial and experimental, etc. We intend to maintain and improve it, but we're not promising anything yet.

For now, the documentation that follows is skeletal.

## Example plugin

The only example plugin that currently exists is https://github.com/NetLogo/ReviewTab. It requires the abmplus branch of NetLogo to run.

## Writing a plugin

To make a plugin, you subclass java.awt.Component (typically you will want to subclass something more specific, for example javax.swing.JPanel). Include a constructor that takes a org.nlogo.window.GUIWorkspace.

Scala example:

    class ReviewTab(workspace: GUIWorkspace) extends JPanel { ... }

Java example:

    public class ReviewTab extends JPanel {
      public ReviewTab(GUIWorkspace workspace) { ... } }

Compile it and make a jar with a manifest with lines like:

    NetLogo-API-Version: 5.0
    Class-Name: org.nlogo.review.ReviewTab

and then put it with the NetLogo directory at e.g. `plugins/ReviewTab/ReviewTab.jar`.  The ReviewTab directory can have arbitrary other stuff in it as well (e.g., the source code, so you can do the development in-place).