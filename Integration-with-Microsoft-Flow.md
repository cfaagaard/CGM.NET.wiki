
Under development…..

It is possible to send data to [Microsoft Flow](https://emea.flow.microsoft.com).

In the beta-test I am sending treatment data when ever there is a sensor change.
This starts a workflow that create a task in [Wunderlist](https://www.wunderlist.com).

See below

![](https://github.com/cfaagaard/CGM.NET/blob/master/Docs/2017-09-14%2016_12_35-Edit%20your%20flow%20_%20Microsoft%20Flow%20and%205%20more%20pages%20%E2%80%8E-%20Microsoft%20Edge.png)

(subject for change)
In order to do this:
1. Create a new workflow with "Request"
2. Paste the following JSON in the request.

`{`
  `"type": "object",`
  `"properties": {`
    `"type": {`
      `"type": "string"`
    `},`
    `"text": {`
      `"type": "string"`
    `},`
    `"date": {`
      `"type": "string"`
    `}`
  `}`
`}`

3. Add a "Switch" to the workflow.

4. In "On" select "type" in "Dynamic Content"

5. Add a "Matching" (the plus sign under the "Switch")

6. Enter "GLUCOSE_SENSOR_CHANGE" in "Equals"

7. Add an "Action" -> "Compose"

8. In the "Compose" in the field "Inputs" add dynamic content and enter the following formula: `addDays(utcnow('yyyy-MM-dd'),6, 'yyyy-MM-dd 11:00:00')` (it adds 6 days from today)

9. Under "Compose" click the plus-sign and add an action. In this case "Wunderlist - Create Task" and fill out the form: 
![](https://github.com/cfaagaard/CGM.NET/blob/master/Docs/2017-09-14%2016_25_57-Microsoft%20Edge.png)

10. Save the workflow.

11. After you saved your workflow the "Request" should now have an "http post url". Copy this.

12. In the settings page in the application you should past in the url:
![](https://github.com/cfaagaard/CGM.NET/blob/master/Docs/2017-09-14%2016_30_38-CGM.NET.png)

Now you will get a wunderlist with task telling you when you need to change the sensor.