


> Written with [StackEdit](https://stackedit.io/).
# Tools

 - [Add Vertices](#add-vertices)
 - [Add Edges](##add-edges)
 - [Select](##Select)
 - [Add Walks](#Add-Walks)

## Add Vertices
Use the Add Vertices tool to add vertices to the canvas. Select the tool in the toolbar, in the Tools menu, or use the keyboard shortcut (V). Click anywhere on the canvas to add a vertex at that position. Any vertices you add will also be added to the [Vertices Sidebar List](https://github.com/DuffyScottC/GraphTheoryHelper/wiki/Inspector).

Vertices will be automatically named by capital letters of the alphabet, in the order in which you add them. You can manually rename vertices by selecting the vertex you want and typing the desired name into the Name textbox in the inspector.

## Add Edges
Use the Add Edges tool to add edges to the canvas between existing vertices. Select the tool in the toolbar, in the Tools menu, or use the keyboard shortcut (E). Edges can only be added between two vertices which have not already been linked with an edge. 

When the tool is selected, available vertices will be highlighted in green. With the tool selected, click any available vertex. Then move your mouse and click the vertex you want to connect to. The edge will be created between the vertices. Click the canvas or any unavailable vertex to cancel an edge. 

When in edge mode, any selected edge will show its curve control point (blue dot). Click and drag the control point to curve the edge. 

## Select
Use the Select tool to select and move elements on the canvas. Click a vertex or an edge to select it. Hold `CTRL` and click to add/remove elements from the selection. Click and drag from empty canvas to select multiple elements at once. (All elements within the selection box will be selected.) Click empty canvas to deselect all selected elements.

Click and drag an element to move it on the canvas. If multiple elements are selected, only one element needs to be moved directly with the mouse to move them all. Edges will stay connected to their vertices. If an edge is selected and moved, it will move both of its vertices with it, regardless of whether its edges are selected or not. 

## Add Walks