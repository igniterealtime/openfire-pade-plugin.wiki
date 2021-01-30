# The Feedback Formular - Allow to Users to give Ratings for your Service

This becomes a new Feature in release V1.3.1. It' an drop-in-replacement of the commercial CallStats service used by the upstrem Jitsi Meeting. 

For the user point of view, it consists of a feedback form that will appear at a gracefull shutdown of a meeting via the hook button. The form will please the user to rate the quality of audio and video using two well-known five-stars selection bars. In addition, there's a text area to allow to leave comments.

## Configuration
The Feedback feature may be customized at the Admin GUI at Pàdé|Jitsi|User Interface|Feedback Page Configuration. They you may
* enable or disable the the feedback form on leaving a meeting
* customize the description message, the placeholder text for the comment textarea, the label of the submit button and the following success and error messages. You may use HTML to format the messages.
You may check you customizing by directly invoke the feedback form via an URL similar to `https://example.com/pade/static/close3.html`

## Evaluation
The user ratings are received by OpenFire. The data set consist of
* the `timestamp` of the rating event
* the `displayName` of the sending participant
* the `callStatsUserName` used by the JVB as an unique anonymous identifier for logging the participants meeting session. This is the ID used for the last, i.e. just ended session.
* if entered, the `comment`
* if rated, the given number of stars for `audio` and `video`

The feedback is stored as an Audit Log entry. At the event colum you'll find it as something like
```
pade feedback A/V-rating: 3/4
```
or a `-`, if unrated. If there is a textual feedback, the length of this message is appended. You may read the user message by using "show details".

The comment is also written into the application log at INFO level as a JSON-formatted string:
```
20210124-144343.843 INFO [Jetty-QTP-BOSH-313] [o.j.o.p.o.FeedbackServlet] {"callStatsUserName":"Wilfrid-qiY","displayName":"jaekel","comment":"OK","audio":"4","video":"2"}
```
If there's no comment or audio/video was unrated, the corresponding tags are left out.