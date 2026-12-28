# Missed call to booked visit (n8n)

An n8n workflow for a local service business. When a call is missed, it prepares a text with a link to a request form. AI sorts the request, and the customer books a free time in Google Calendar.

![Demo at 3x speed: a customer fills in the form, picks a time, and the visit appears in the calendar](docs/demo.gif)

[Full video, 1 minute](docs/demo.mp4)

> This is a demo project, not client work. "Northside Home Services" is a made-up company. The two Twilio SMS nodes are turned off, so no real texts are sent.

## What it does

1. **Missed call.** A webhook receives the call status. If the call was missed, the workflow prepares a text with the form link. The same caller is not texted twice within 10 minutes.
2. **Request form.** The customer leaves their name, phone and problem. AI labels the type of request and its urgency, and writes a one-line summary.
3. **Next step.** Fixed rules, not the AI, choose what happens:

   | Request | Result |
   |---|---|
   | Normal service request | Customer picks a visit time |
   | Emergency | Page with the emergency number, plus a text to the on-call person (off in the demo) |
   | Not our service, or spam | Polite decline |
   | AI failed, or the phone number is not valid | Saved for a person to check |

4. **Booking.** Only free times are shown. The calendar is checked again just before booking, and if the time was taken, the customer picks another one.

![The workflow in n8n](docs/workflow.png)

## Built with

n8n, JavaScript (Code nodes), OpenAI `gpt-5.4-mini`, Google Calendar, n8n Data Tables, Twilio (off in the demo).

## Try it

1. In n8n, create a workflow and choose **Import from File**, then select [`workflow.json`](workflow.json).
2. Add your own credentials to **Chat model** and to the three Google Calendar nodes. The file contains no keys.
3. Set the working hours, time zone and visit length at the top of **Settings and clean-up**.
4. Run it from **Request form** and fill in the form.

To test a missed call, click **Execute workflow** from the **Missed call** node and send:

```bash
curl -X POST "https://YOUR-N8N/webhook-test/missed-call" \
  -H "Content-Type: application/json" \
  -d '{"From": "+15550100199", "CallStatus": "no-answer"}'
```

To send real texts, add Twilio credentials, set your own numbers in the two Twilio nodes and enable them.

## What was tested

Run by hand in n8n Cloud: a normal booking, an emergency request, and a missed call with the text prepared but not sent. Real SMS delivery and a live phone line were not tested.
