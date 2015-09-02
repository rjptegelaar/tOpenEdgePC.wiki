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


