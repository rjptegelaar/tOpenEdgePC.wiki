# OpenEdge 11.0 (will probably work for lower and higher versions as well)

The only OpenEdge version I have access to be OpenEdge 11.0, so I will explain the configuration procedure using this version. Configuration may differ slightly for other OpenEdge versions, so if you happen to get it to work for another OpenEdge send me the differences (just create an issue) and I will add another chapter to this wiki.

1. Import the component into your Talend Data Integration Open Studio ([See Talend help on the subject](https://help.talend.com/display/KB/Installing+a+custom+component) or just copy the entire zip into the plugins/org.talend.designer.components.localprovider directory).
2. Drag the tOpenEdgePC onto the canvas. The component is located under Progress > OpenEdge.
3. Set the Appserver connection properties. By default it connects to your local nameserver to the esbbroker 'AppServer://localhost:5162/esbbroker1', using the username 'user1', no password, a Session Free session model and service name 'esbbroker1'. IF you haven't changed any settings on the esbbroker, it should connect out of the box. If you want to change the default configuration you can of course do so. Most of the configuration is pretty self explanatory if you know how the appserver works.
4. Add the OpenEdge libraries. For the component to work, you need to add several jar files from your OpenEdge installation. These are not packaged with the component because they are obviously property of Progress Software and you can't just redistribute them. But if you have OpenEdge installed on your machine, they can be added easily. The jar files are located in your Progress installation directory under the java directory and the java/ext directory. These are the ones I used, maybe not all of them are necessary, just create an issue if you get it to work with less, or if you needed more.
**You will always need o4glrt.jar**. These I have needed in some cases, but not always.<br/>
 * common.jar
 * commonj.sdo.jar
 * ecore.jar
 * ecore.change.jar
 * ecore.xmi.jar
 * ecore.sdo.jar
 * ecore.resources.jar<br/>
I usually just add them all. Better safe than sorry (in the later versions of Talend, you will be prompted for the o4glrt.jar, just point to the same .jar file and it will work fine.).
5. Everything is in place to connect to the appserver. Now you just need to point to the correct procedure and specify the input and output parameters. Here are a few things you need to know:
 * The component only works if you have at least one input parameter and one output parameter.
 * The parameters are mapped by the order they are declared in the OpenEdge procedure, not the name of the parameter. So always make sure the order is correct. For mapping types see the 'Mapping Talend types to OpenEdge types' page.
 * All columns that you want to use in the mapping must be in the output side of the Talend schema. If there not on the output side, they will not show up as an option.
 * If you want to use the same Column for input and output, use input-output modus. Just adding the same one as input and output, doesn't work.
6. Build your job!

