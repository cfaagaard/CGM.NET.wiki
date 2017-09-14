It is possible to send data to [Microsoft Flow](https://emea.flow.microsoft.com).

In the betta-test I am sending treatment data when ever there is a sensor change.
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