----------------------------------------------------------------------------------------------------
Settings in Playground or at any place where code can be executed
----------------------------------------------------------------------------------------------------
Clear all data

    RWDiagram refresh. 

After this all data is to be reloaded from file or rebuild. Do this as a workaround to prevent inconsistencies that may occur if a model is extracted with new data. In this case some objects may be missed in the diagram if no refresh is done. Use this also to limit the memory consumption.

    RWDiagram currentLayoutName:  'My Layout'.

    RWDiagram currentLayoutName.
    RWDiagram listLayouts.
    RWDiagram list.

    RWDiagram isReading.
    RWDiagram read.
    RWDiagram inActive.

    RWDiagram isReadingPosition.
    RWDiagram readPositions.
    RWDiagram inActivePositions.

    RWDiagram isReadingLayers.
    RWDiagram readLayers: -200.
    RWDiagram inActiveLayers.

    RWDiagram preventOverlapping.
    RWDiagram lCPORepeat: 10.
    RWDiagram lCPOSpace: 1.

Display the actual setting for the space:

    RWDiagram lCPOSpace
    RWDiagram lCPOMaxChecks: 10000000.
    RWDiagram allowOverlapping.
    RWDiagram lCPOMaxChecks.

Display the current number of iterations:

    RWDiagram lCPORepeat

To suppress box and names for packages and classes
(technically the boxes are still there and can be dragged)

    RWDiagram packageBoxSuppressed: true.
    RWDiagram classBoxSuppressed: true.

revert by setting to false.

To change the color for the comment in the current layout (for instance transparent):

    RWDiagram commentColor: Color transparent.

Returns the informations on the processed view

    RWDiagram processedRTView

To read data from a file call:

    RWDiagram readFromFile: 'MyFileNameWithOrWithoutPath.xml'.

The data is loaded to the current view. Existing data is not deleted but overwritten.

To save data to a file call:

    RWDiagram writeToFile: 'MyFileNameWithOrWithoutPath.xml'.

The system saves the data of the current view.

Read a file named like the current Layout from a given path

    RWDiagram  readFromPath: 'MyPath'

To remove all temporary appearance changers from the current layout:

    RWDiagram removeTemporary

It is possible to display names anonymized. Use with care. Errors may occur if settings are saved while this option is active. Set the parameter to false if needed. The parameter will always be reset when a diagram is successcully displayed:
    
    RWDiagramAnonymize anonymize: true.

----------------------------------------------------------------------------------------------------
A Moose Element is inspected
----------------------------------------------------------------------------------------------------
This methods can also be used on a RWDiagramElement

    RWDiagram highlightIncludingMe: true usedByLayers: 1 usingLayers: 1 to: self.

To remove (RWDiagram removeTemporary) can also be performed while inspecting the view.

    RWDiagram suppressOthersUsedByLayers: 1 usingLayers: 1 to: self.

To comment (add &#60;br&#62; for line break):

    RWDiagram comment: 'My comment<br>Second Line of comment.' to: self.

To remove the appearance changers:

    RWDiagram removeAppearanceChangersFrom: self.

To color a Component of the processed view explicitely:
Navigate to the FAMIX element (for instance in the Moose Panel) and execute:

    RWDiagram color: Color myColor FAMIXComponent: self.

replace myColor with a valid color (green, yellow, ...)

To exclude a package, class, ... together with all sub elements from a diagram (stored to file):
Open the element in an inspector and call (replace true with false to undo):

    RWDiagram suppressWithChildren: true to: self.

----------------------------------------------------------------------------------------------------
The raw tab of a view is inspected
----------------------------------------------------------------------------------------------------

Store positions:

    RWDiagram rememberRTView: self view.

Save positions and other informations to file:

    RWDiagram write: self view toPath: 'MyPath'.

Store positions and save to file in one statements (Performs the previous statements after each other):

    RWDiagram rememberWrite: self view toPath: 'MyPath'.

Set processed view explicitely. Needed if this view is not the last that was executed.

    RWDiagram processedRTView: self view.

Set current layout to the one that corresponds to a diagram:

    RWDiagram setCurrentLayout: self view.

What is the layout the view belongs to?

    RWDiagram layoutForRTView: self view.