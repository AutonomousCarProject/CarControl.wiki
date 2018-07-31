<script type="text/javascript"><!-- try { if (location.href.indexOf('is-external=true') == -1) { parent.document.title="SpeedControlModule"; } } catch(err) { } //--> var methods = {"i0":10,"i1":10,"i2":10,"i3":10,"i4":10,"i5":10,"i6":10,"i7":10,"i8":10,"i9":10,"i10":10,"i11":10,"i12":10,"i13":10,"i14":10,"i15":10,"i16":10,"i17":10,"i18":10,"i19":10,"i20":10,"i21":10}; var tabs = {65535:["t0","All Methods"],2:["t2","Instance Methods"],8:["t4","Concrete Methods"]}; var altColor = "altColor"; var rowColor = "rowColor"; var tableTab = "tableTab"; var activeTableTab = "activeTableTab";</script>

<noscript>

<div>JavaScript is disabled on your browser.</div>

</noscript>

<div class="topNav"><a name="navbar.top"></a>

<div class="skipNav">[Skip navigation links](#skip.navbar.top "Skip navigation links")</div>

<a name="navbar.top.firstrow"></a>

*   [Overview](../../../overview-summary.html)
*   [Package](package-summary.html)
*   Class
*   [Use](class-use/SpeedControlModule.html)
*   [Tree](package-tree.html)
*   [Deprecated](../../../deprecated-list.html)
*   [Index](../../../index-files/index-1.html)
*   [Help](../../../help-doc.html)

</div>

<div class="subNav">

*   [<span class="typeNameLink">Prev Class</span>](../../../com/apw/speedcon/SizeConstants.html "class in com.apw.speedcon")
*   Next Class

*   [Frames](../../../index.html?com/apw/speedcon/SpeedControlModule.html)
*   [No Frames](SpeedControlModule.html)

*   [All Classes](../../../allclasses-noframe.html)

<div><script type="text/javascript"><!-- allClassesLink = document.getElementById("allclasses_navbar_top"); if(window==top) { allClassesLink.style.display = "block"; } else { allClassesLink.style.display = "none"; } //--></script></div>

<div>

*   Summary: 
*   Nested | 
*   [Field](#field.summary) | 
*   [Constr](#constructor.summary) | 
*   [Method](#method.summary)

*   Detail: 
*   [Field](#field.detail) | 
*   [Constr](#constructor.detail) | 
*   [Method](#method.detail)

</div>

<a name="skip.navbar.top"></a></div>

<div class="header">

<div class="subTitle">com.apw.speedcon</div>

## Class SpeedControlModule

</div>

<div class="contentContainer">

*   java.lang.Object
*   *   com.apw.speedcon.SpeedControlModule

<div class="description">

*   <dl>

    <dt>All Implemented Interfaces:</dt>

    <dd>[Module](../../../com/apw/carcontrol/Module.html "interface in com.apw.carcontrol")</dd>

    </dl>

    * * *

    <pre>public class <span class="typeNameLabel">SpeedControlModule</span>
    extends java.lang.Object
    implements [Module](../../../com/apw/carcontrol/Module.html "interface in com.apw.carcontrol")</pre>

</div>

<div class="summary">

*   *   <a name="field.summary"></a>

        ### Field Summary

        <table class="memberSummary" border="0" cellpadding="3" cellspacing="0" summary="Field Summary table, listing fields, and an explanation"><caption><span>Fields</span><span class="tabEnd"> </span></caption>

        <tbody>

        <tr>

        <th class="colFirst" scope="col">Modifier and Type</th>

        <th class="colLast" scope="col">Field and Description</th>

        </tr>

        <tr class="altColor">

        <td class="colFirst">`private [CameraCalibration](../../../com/apw/speedcon/CameraCalibration.html "class in com.apw.speedcon")`</td>

        <td class="colLast">`<span class="memberNameLink">[cameraCalibrator](../../../com/apw/speedcon/SpeedControlModule.html#cameraCalibrator)</span>` </td>

        </tr>

        <tr class="rowColor">

        <td class="colFirst">`private java.util.List<[MovingBlob](../../../com/apw/pedestrians/blobtrack/MovingBlob.html "class in com.apw.pedestrians.blobtrack")>`</td>

        <td class="colLast">`<span class="memberNameLink">[currentBlobs](../../../com/apw/speedcon/SpeedControlModule.html#currentBlobs)</span>` </td>

        </tr>

        <tr class="altColor">

        <td class="colFirst">`private double`</td>

        <td class="colLast">`<span class="memberNameLink">[currentEstimatedSpeed](../../../com/apw/speedcon/SpeedControlModule.html#currentEstimatedSpeed)</span>` </td>

        </tr>

        <tr class="rowColor">

        <td class="colFirst">`private double`</td>

        <td class="colLast">`<span class="memberNameLink">[desiredSpeed](../../../com/apw/speedcon/SpeedControlModule.html#desiredSpeed)</span>` </td>

        </tr>

        <tr class="altColor">

        <td class="colFirst">`private boolean`</td>

        <td class="colLast">`<span class="memberNameLink">[emergencyStop](../../../com/apw/speedcon/SpeedControlModule.html#emergencyStop)</span>` </td>

        </tr>

        <tr class="rowColor">

        <td class="colFirst">`private boolean`</td>

        <td class="colLast">`<span class="memberNameLink">[go](../../../com/apw/speedcon/SpeedControlModule.html#go)</span>` </td>

        </tr>

        <tr class="altColor">

        <td class="colFirst">`private [PedestrianDetector](../../../com/apw/pedestrians/PedestrianDetector.html "class in com.apw.pedestrians")`</td>

        <td class="colLast">`<span class="memberNameLink">[pedDetect](../../../com/apw/speedcon/SpeedControlModule.html#pedDetect)</span>` </td>

        </tr>

        <tr class="rowColor">

        <td class="colFirst">`private java.util.ArrayList<[MovingBlob](../../../com/apw/pedestrians/blobtrack/MovingBlob.html "class in com.apw.pedestrians.blobtrack")>`</td>

        <td class="colLast">`<span class="memberNameLink">[stopObjects](../../../com/apw/speedcon/SpeedControlModule.html#stopObjects)</span>` </td>

        </tr>

        </tbody>

        </table>

    *   <a name="constructor.summary"></a>

        ### Constructor Summary

        <table class="memberSummary" border="0" cellpadding="3" cellspacing="0" summary="Constructor Summary table, listing constructors, and an explanation"><caption><span>Constructors</span><span class="tabEnd"> </span></caption>

        <tbody>

        <tr>

        <th class="colOne" scope="col">Constructor and Description</th>

        </tr>

        <tr class="altColor">

        <td class="colOne">`<span class="memberNameLink">[SpeedControlModule](../../../com/apw/speedcon/SpeedControlModule.html#SpeedControlModule--)</span>()` </td>

        </tr>

        </tbody>

        </table>

    *   <a name="method.summary"></a>

        ### Method Summary

        <table class="memberSummary" border="0" cellpadding="3" cellspacing="0" summary="Method Summary table, listing methods, and an explanation"><caption><span id="t0" class="activeTableTab"><span>All Methods</span><span class="tabEnd"> </span></span><span id="t2" class="tableTab"><span>[Instance Methods](javascript:show(2);)</span><span class="tabEnd"> </span></span><span id="t4" class="tableTab"><span>[Concrete Methods](javascript:show(8);)</span><span class="tabEnd"> </span></span></caption>

        <tbody>

        <tr>

        <th class="colFirst" scope="col">Modifier and Type</th>

        <th class="colLast" scope="col">Method and Description</th>

        </tr>

        <tr id="i0" class="altColor">

        <td class="colFirst">`void`</td>

        <td class="colLast">`<span class="memberNameLink">[calculateDesiredSpeed](../../../com/apw/speedcon/SpeedControlModule.html#calculateDesiredSpeed-double-int-)</span>(double wheelAngle, int manualSpeed)` </td>

        </tr>

        <tr id="i1" class="rowColor">

        <td class="colFirst">`void`</td>

        <td class="colLast">`<span class="memberNameLink">[calculateEstimatedSpeed](../../../com/apw/speedcon/SpeedControlModule.html#calculateEstimatedSpeed-int-)</span>(int gasAmount)` </td>

        </tr>

        <tr id="i2" class="altColor">

        <td class="colFirst">`boolean`</td>

        <td class="colLast">`<span class="memberNameLink">[detectBlobOverlappingBlob](../../../com/apw/speedcon/SpeedControlModule.html#detectBlobOverlappingBlob-com.apw.pedestrians.blobtrack.MovingBlob-com.apw.pedestrians.blobtrack.MovingBlob-)</span>([MovingBlob](../../../com/apw/pedestrians/blobtrack/MovingBlob.html "class in com.apw.pedestrians.blobtrack") outsideBlob, [MovingBlob](../../../com/apw/pedestrians/blobtrack/MovingBlob.html "class in com.apw.pedestrians.blobtrack") insideBlob)` </td>

        </tr>

        <tr id="i3" class="rowColor">

        <td class="colFirst">`int`</td>

        <td class="colLast">`<span class="memberNameLink">[detectLight](../../../com/apw/speedcon/SpeedControlModule.html#detectLight-com.apw.pedestrians.blobtrack.MovingBlob-java.util.List-)</span>([MovingBlob](../../../com/apw/pedestrians/blobtrack/MovingBlob.html "class in com.apw.pedestrians.blobtrack") blob, java.util.List<[MovingBlob](../../../com/apw/pedestrians/blobtrack/MovingBlob.html "class in com.apw.pedestrians.blobtrack")> bloblist)` </td>

        </tr>

        <tr id="i4" class="altColor">

        <td class="colFirst">`boolean`</td>

        <td class="colLast">`<span class="memberNameLink">[detectStopSign](../../../com/apw/speedcon/SpeedControlModule.html#detectStopSign-com.apw.pedestrians.blobtrack.MovingBlob-)</span>([MovingBlob](../../../com/apw/pedestrians/blobtrack/MovingBlob.html "class in com.apw.pedestrians.blobtrack") blob)` </td>

        </tr>

        <tr id="i5" class="rowColor">

        <td class="colFirst">`private void`</td>

        <td class="colLast">`<span class="memberNameLink">[determineStop](../../../com/apw/speedcon/SpeedControlModule.html#determineStop-com.apw.pedestrians.blobtrack.MovingBlob-)</span>([MovingBlob](../../../com/apw/pedestrians/blobtrack/MovingBlob.html "class in com.apw.pedestrians.blobtrack") closestBlob)` </td>

        </tr>

        <tr id="i6" class="altColor">

        <td class="colFirst">`void`</td>

        <td class="colLast">`<span class="memberNameLink">[emergencyStop](../../../com/apw/speedcon/SpeedControlModule.html#emergencyStop--)</span>()` </td>

        </tr>

        <tr id="i7" class="rowColor">

        <td class="colFirst">`java.util.List<[MovingBlob](../../../com/apw/pedestrians/blobtrack/MovingBlob.html "class in com.apw.pedestrians.blobtrack")>`</td>

        <td class="colLast">`<span class="memberNameLink">[getBlobs](../../../com/apw/speedcon/SpeedControlModule.html#getBlobs--)</span>()` </td>

        </tr>

        <tr id="i8" class="altColor">

        <td class="colFirst">`[CameraCalibration](../../../com/apw/speedcon/CameraCalibration.html "class in com.apw.speedcon")`</td>

        <td class="colLast">`<span class="memberNameLink">[getCalibrator](../../../com/apw/speedcon/SpeedControlModule.html#getCalibrator--)</span>()` </td>

        </tr>

        <tr id="i9" class="rowColor">

        <td class="colFirst">`int`</td>

        <td class="colLast">`<span class="memberNameLink">[getDesiredSpeed](../../../com/apw/speedcon/SpeedControlModule.html#getDesiredSpeed--)</span>()` </td>

        </tr>

        <tr id="i10" class="altColor">

        <td class="colFirst">`boolean`</td>

        <td class="colLast">`<span class="memberNameLink">[getEmergencyStop](../../../com/apw/speedcon/SpeedControlModule.html#getEmergencyStop--)</span>()` </td>

        </tr>

        <tr id="i11" class="rowColor">

        <td class="colFirst">`double`</td>

        <td class="colLast">`<span class="memberNameLink">[getEstimatedSpeed](../../../com/apw/speedcon/SpeedControlModule.html#getEstimatedSpeed--)</span>()` </td>

        </tr>

        <tr id="i12" class="altColor">

        <td class="colFirst">`int`</td>

        <td class="colLast">`<span class="memberNameLink">[getNextSpeed](../../../com/apw/speedcon/SpeedControlModule.html#getNextSpeed--)</span>()` </td>

        </tr>

        <tr id="i13" class="rowColor">

        <td class="colFirst">`private double`</td>

        <td class="colLast">`<span class="memberNameLink">[getStopReal](../../../com/apw/speedcon/SpeedControlModule.html#getStopReal-com.apw.pedestrians.blobtrack.MovingBlob-)</span>([MovingBlob](../../../com/apw/pedestrians/blobtrack/MovingBlob.html "class in com.apw.pedestrians.blobtrack") stopBlob)` </td>

        </tr>

        <tr id="i14" class="altColor">

        <td class="colFirst">`void`</td>

        <td class="colLast">`<span class="memberNameLink">[initialize](../../../com/apw/speedcon/SpeedControlModule.html#initialize-com.apw.carcontrol.CarControl-)</span>([CarControl](../../../com/apw/carcontrol/CarControl.html "interface in com.apw.carcontrol") control)`

        <div class="block">Initialize the driver constants with the ones needed for this module</div>

        </td>

        </tr>

        <tr id="i15" class="rowColor">

        <td class="colFirst">`void`</td>

        <td class="colLast">`<span class="memberNameLink">[onUpdate](../../../com/apw/speedcon/SpeedControlModule.html#onUpdate-com.apw.carcontrol.CarControl-)</span>([CarControl](../../../com/apw/carcontrol/CarControl.html "interface in com.apw.carcontrol") control)` </td>

        </tr>

        <tr id="i16" class="altColor">

        <td class="colFirst">`void`</td>

        <td class="colLast">`<span class="memberNameLink">[paint](../../../com/apw/speedcon/SpeedControlModule.html#paint-com.apw.carcontrol.CarControl-java.awt.Graphics-)</span>([CarControl](../../../com/apw/carcontrol/CarControl.html "interface in com.apw.carcontrol") control, java.awt.Graphics g)`

        <div class="block">Draws on the screen based on info from the CarControl.</div>

        </td>

        </tr>

        <tr id="i17" class="rowColor">

        <td class="colFirst">`void`</td>

        <td class="colLast">`<span class="memberNameLink">[setEmergencyStop](../../../com/apw/speedcon/SpeedControlModule.html#setEmergencyStop-boolean-)</span>(boolean emer)` </td>

        </tr>

        <tr id="i18" class="altColor">

        <td class="colFirst">`void`</td>

        <td class="colLast">`<span class="memberNameLink">[update](../../../com/apw/speedcon/SpeedControlModule.html#update-com.apw.carcontrol.CarControl-)</span>([CarControl](../../../com/apw/carcontrol/CarControl.html "interface in com.apw.carcontrol") control)`

        <div class="block">Update the CarControl with new data (steering/speed/image values).</div>

        </td>

        </tr>

        <tr id="i19" class="rowColor">

        <td class="colFirst">`private void`</td>

        <td class="colLast">`<span class="memberNameLink">[updateStop](../../../com/apw/speedcon/SpeedControlModule.html#updateStop--)</span>()` </td>

        </tr>

        <tr id="i20" class="altColor">

        <td class="colFirst">`void`</td>

        <td class="colLast">`<span class="memberNameLink">[updateStopLight](../../../com/apw/speedcon/SpeedControlModule.html#updateStopLight--)</span>()` </td>

        </tr>

        <tr id="i21" class="rowColor">

        <td class="colFirst">`void`</td>

        <td class="colLast">`<span class="memberNameLink">[updateStopSign](../../../com/apw/speedcon/SpeedControlModule.html#updateStopSign--)</span>()` </td>

        </tr>

        </tbody>

        </table>

        *   <a name="methods.inherited.from.class.java.lang.Object"></a>

            ### Methods inherited from class java.lang.Object

            `clone, equals, finalize, getClass, hashCode, notify, notifyAll, toString, wait, wait, wait`

</div>

<div class="details">

*   *   <a name="field.detail"></a>

        ### Field Detail

        <a name="currentEstimatedSpeed"></a>
        *   #### currentEstimatedSpeed

            <pre>private double currentEstimatedSpeed</pre>

            <a name="desiredSpeed"></a>
        *   #### desiredSpeed

            <pre>private double desiredSpeed</pre>

            <a name="emergencyStop"></a>
        *   #### emergencyStop

            <pre>private boolean emergencyStop</pre>

            <a name="go"></a>
        *   #### go

            <pre>private boolean go</pre>

            <a name="pedDetect"></a>
        *   #### pedDetect

            <pre>private [PedestrianDetector](../../../com/apw/pedestrians/PedestrianDetector.html "class in com.apw.pedestrians") pedDetect</pre>

            <a name="cameraCalibrator"></a>
        *   #### cameraCalibrator

            <pre>private [CameraCalibration](../../../com/apw/speedcon/CameraCalibration.html "class in com.apw.speedcon") cameraCalibrator</pre>

            <a name="currentBlobs"></a>
        *   #### currentBlobs

            <pre>private java.util.List<[MovingBlob](../../../com/apw/pedestrians/blobtrack/MovingBlob.html "class in com.apw.pedestrians.blobtrack")> currentBlobs</pre>

            <a name="stopObjects"></a>
        *   #### stopObjects

            <pre>private java.util.ArrayList<[MovingBlob](../../../com/apw/pedestrians/blobtrack/MovingBlob.html "class in com.apw.pedestrians.blobtrack")> stopObjects</pre>

    *   <a name="constructor.detail"></a>

        ### Constructor Detail

        <a name="SpeedControlModule--"></a>
        *   #### SpeedControlModule

            <pre>public SpeedControlModule()</pre>

    *   <a name="method.detail"></a>

        ### Method Detail

        <a name="initialize-com.apw.carcontrol.CarControl-"></a>
        *   #### initialize

            <pre>public void initialize([CarControl](../../../com/apw/carcontrol/CarControl.html "interface in com.apw.carcontrol") control)</pre>

            <div class="block"><span class="descfrmTypeLabel">Description copied from interface: `[Module](../../../com/apw/carcontrol/Module.html#initialize-com.apw.carcontrol.CarControl-)`</span></div>

            <div class="block">Initialize the driver constants with the ones needed for this module</div>

            <dl>

            <dt><span class="overrideSpecifyLabel">Specified by:</span></dt>

            <dd>`[initialize](../../../com/apw/carcontrol/Module.html#initialize-com.apw.carcontrol.CarControl-)` in interface `[Module](../../../com/apw/carcontrol/Module.html "interface in com.apw.carcontrol")`</dd>

            <dt><span class="seeLabel">See Also:</span></dt>

            <dd>[`DriverCons`](../../../com/apw/apw3/DriverCons.html "class in com.apw.apw3")</dd>

            </dl>

            <a name="update-com.apw.carcontrol.CarControl-"></a>
        *   #### update

            <pre>public void update([CarControl](../../../com/apw/carcontrol/CarControl.html "interface in com.apw.carcontrol") control)</pre>

            <div class="block"><span class="descfrmTypeLabel">Description copied from interface: `[Module](../../../com/apw/carcontrol/Module.html#update-com.apw.carcontrol.CarControl-)`</span></div>

            <div class="block">Update the CarControl with new data (steering/speed/image values).</div>

            <dl>

            <dt><span class="overrideSpecifyLabel">Specified by:</span></dt>

            <dd>`[update](../../../com/apw/carcontrol/Module.html#update-com.apw.carcontrol.CarControl-)` in interface `[Module](../../../com/apw/carcontrol/Module.html "interface in com.apw.carcontrol")`</dd>

            <dt><span class="paramLabel">Parameters:</span></dt>

            <dd>`control` - The CarControl to update.</dd>

            </dl>

            <a name="paint-com.apw.carcontrol.CarControl-java.awt.Graphics-"></a>
        *   #### paint

            <pre>public void paint([CarControl](../../../com/apw/carcontrol/CarControl.html "interface in com.apw.carcontrol") control,
                              java.awt.Graphics g)</pre>

            <div class="block"><span class="descfrmTypeLabel">Description copied from interface: `[Module](../../../com/apw/carcontrol/Module.html#paint-com.apw.carcontrol.CarControl-java.awt.Graphics-)`</span></div>

            <div class="block">Draws on the screen based on info from the CarControl.</div>

            <dl>

            <dt><span class="overrideSpecifyLabel">Specified by:</span></dt>

            <dd>`[paint](../../../com/apw/carcontrol/Module.html#paint-com.apw.carcontrol.CarControl-java.awt.Graphics-)` in interface `[Module](../../../com/apw/carcontrol/Module.html "interface in com.apw.carcontrol")`</dd>

            <dt><span class="paramLabel">Parameters:</span></dt>

            <dd>`control` - The CarControl to source data from.</dd>

            </dl>

            <a name="onUpdate-com.apw.carcontrol.CarControl-"></a>
        *   #### onUpdate

            <pre>public void onUpdate([CarControl](../../../com/apw/carcontrol/CarControl.html "interface in com.apw.carcontrol") control)</pre>

            <a name="detectBlobOverlappingBlob-com.apw.pedestrians.blobtrack.MovingBlob-com.apw.pedestrians.blobtrack.MovingBlob-"></a>
        *   #### detectBlobOverlappingBlob

            <pre>public boolean detectBlobOverlappingBlob([MovingBlob](../../../com/apw/pedestrians/blobtrack/MovingBlob.html "class in com.apw.pedestrians.blobtrack") outsideBlob,
                                                     [MovingBlob](../../../com/apw/pedestrians/blobtrack/MovingBlob.html "class in com.apw.pedestrians.blobtrack") insideBlob)</pre>

            <a name="calculateDesiredSpeed-double-int-"></a>
        *   #### calculateDesiredSpeed

            <pre>public void calculateDesiredSpeed(double wheelAngle,
                                              int manualSpeed)</pre>

            <a name="getNextSpeed--"></a>
        *   #### getNextSpeed

            <pre>public int getNextSpeed()</pre>

            <a name="determineStop-com.apw.pedestrians.blobtrack.MovingBlob-"></a>
        *   #### determineStop

            <pre>private void determineStop([MovingBlob](../../../com/apw/pedestrians/blobtrack/MovingBlob.html "class in com.apw.pedestrians.blobtrack") closestBlob)</pre>

            <a name="getStopReal-com.apw.pedestrians.blobtrack.MovingBlob-"></a>
        *   #### getStopReal

            <pre>private double getStopReal([MovingBlob](../../../com/apw/pedestrians/blobtrack/MovingBlob.html "class in com.apw.pedestrians.blobtrack") stopBlob)</pre>

            <a name="getEstimatedSpeed--"></a>
        *   #### getEstimatedSpeed

            <pre>public double getEstimatedSpeed()</pre>

            <a name="calculateEstimatedSpeed-int-"></a>
        *   #### calculateEstimatedSpeed

            <pre>public void calculateEstimatedSpeed(int gasAmount)</pre>

            <a name="updateStop--"></a>
        *   #### updateStop

            <pre>private void updateStop()</pre>

            <a name="updateStopSign--"></a>
        *   #### updateStopSign

            <pre>public void updateStopSign()</pre>

            <a name="updateStopLight--"></a>
        *   #### updateStopLight

            <pre>public void updateStopLight()</pre>

            <a name="getEmergencyStop--"></a>
        *   #### getEmergencyStop

            <pre>public boolean getEmergencyStop()</pre>

            <a name="setEmergencyStop-boolean-"></a>
        *   #### setEmergencyStop

            <pre>public void setEmergencyStop(boolean emer)</pre>

            <a name="getDesiredSpeed--"></a>
        *   #### getDesiredSpeed

            <pre>public int getDesiredSpeed()</pre>

            <a name="detectStopSign-com.apw.pedestrians.blobtrack.MovingBlob-"></a>
        *   #### detectStopSign

            <pre>public boolean detectStopSign([MovingBlob](../../../com/apw/pedestrians/blobtrack/MovingBlob.html "class in com.apw.pedestrians.blobtrack") blob)</pre>

            <a name="getBlobs--"></a>
        *   #### getBlobs

            <pre>public java.util.List<[MovingBlob](../../../com/apw/pedestrians/blobtrack/MovingBlob.html "class in com.apw.pedestrians.blobtrack")> getBlobs()</pre>

            <a name="detectLight-com.apw.pedestrians.blobtrack.MovingBlob-java.util.List-"></a>
        *   #### detectLight

            <pre>public int detectLight([MovingBlob](../../../com/apw/pedestrians/blobtrack/MovingBlob.html "class in com.apw.pedestrians.blobtrack") blob,
                                   java.util.List<[MovingBlob](../../../com/apw/pedestrians/blobtrack/MovingBlob.html "class in com.apw.pedestrians.blobtrack")> bloblist)</pre>

            <a name="getCalibrator--"></a>
        *   #### getCalibrator

            <pre>public [CameraCalibration](../../../com/apw/speedcon/CameraCalibration.html "class in com.apw.speedcon") getCalibrator()</pre>

            <a name="emergencyStop--"></a>
        *   #### emergencyStop

            <pre>public void emergencyStop()</pre>

</div>

</div>

<div class="bottomNav"><a name="navbar.bottom"></a>

<div class="skipNav">[Skip navigation links](#skip.navbar.bottom "Skip navigation links")</div>

<a name="navbar.bottom.firstrow"></a>

*   [Overview](../../../overview-summary.html)
*   [Package](package-summary.html)
*   Class
*   [Use](class-use/SpeedControlModule.html)
*   [Tree](package-tree.html)
*   [Deprecated](../../../deprecated-list.html)
*   [Index](../../../index-files/index-1.html)
*   [Help](../../../help-doc.html)

</div>

<div class="subNav">

*   [<span class="typeNameLink">Prev Class</span>](../../../com/apw/speedcon/SizeConstants.html "class in com.apw.speedcon")
*   Next Class

*   [Frames](../../../index.html?com/apw/speedcon/SpeedControlModule.html)
*   [No Frames](SpeedControlModule.html)

*   [All Classes](../../../allclasses-noframe.html)

<div><script type="text/javascript"><!-- allClassesLink = document.getElementById("allclasses_navbar_bottom"); if(window==top) { allClassesLink.style.display = "block"; } else { allClassesLink.style.display = "none"; } //--></script></div>

<div>

*   Summary: 
*   Nested | 
*   [Field](#field.summary) | 
*   [Constr](#constructor.summary) | 
*   [Method](#method.summary)

*   Detail: 
*   [Field](#field.detail) | 
*   [Constr](#constructor.detail) | 
*   [Method](#method.detail)

</div>

<a name="skip.navbar.bottom"></a></div>