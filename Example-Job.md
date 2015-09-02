# Example job
Descriptions are good, but examples are better, so let’s create a sample job and run it.

1. The first thing we need is a procedure to run. Create a sample procedure and name it ‘test.p’. This is the default value when you drag the component onto the canvas, so it will save you precious seconds. Next edit the procedure, add the following content.
`DEFINE INPUT PARAMETER pic_name AS CHAR NO-UNDO.`
`DEFINE OUTPUT PARAMETER poc_message AS CHAR NO-UNDO.`
`ASSIGN poc_message = "Hello World, brought to you by: ":U + pic_name.`
2. Now save your procedure inside the default work directory for OpenEdge.
3. Next we need to turn on the appserver. Start esbbroker1, it’s preconfigured so it will save you even more precious seconds.
4. Open the Talend Open Studio.
5. Create a job called OpenEdgeJob.
6. Drag a tFixedFlowInput component onto the canvas.
7. Edit the schema, add a Column with the name 'name' and the type String. So far, it should look something like [this](https://github.com/rjptegelaar/tOpenEdgePC/blob/master/screens/step1.jpg).
8. Enter your name as the value for the 'name' Column.
9. Now add a tOpenEdgePC component and a tLogRow component. Connect the tFixedFlowInput to the tOpenEdgePC component and the tOpenEdgePC component to the tLogRow component.
10. Propagate the 'name' Column to the other components and add a Column called 'message' to the output schema of the tOpenEdgePC step and propagate the schema. The schema should now look something like [this](https://github.com/rjptegelaar/tOpenEdgePC/blob/master/screens/step2.jpg).
11. No let's configure the tOpenEdgePC component. All the connection properties are already correct, all we need to do is to specify the procedure arguments. Add two arguments, first 'name' as input, then 'message' as output. Choose CHARACTER as data type. The result should look something like [this](https://github.com/rjptegelaar/tOpenEdgePC/blob/master/screens/step3.jpg).
12. You will notice there is still a red cross over the component. We need to configure one more thing in the advanced properties tab. We need to add the jars mentioned in the chapter 'Configuring the component.
13. Now you are ready to run the job, the end result should look something like [this](https://github.com/rjptegelaar/tOpenEdgePC/blob/master/screens/step4.jpg).
14. And now it's time for some celebratory coffee and some Dilbert!