This is the very first draft for the `Home page`. For this view I will be using the Channels API:

```
http://fetd.prod.cps.awseuwest1.itvcloud.zone/platform/itvonline/samsung/channels?broadcaster=ITV
````

This is the data I am going to use, `"channel"`and `"href"`

```json
  {
        "channel": "ITV",
        "_links": {
          "productions": {
            "href": "http://fetd.prod.cps.awseuwest1.itvcloud.zone/platform/itvonline/samsung/productions?grouping=latestPerProgramme&channelId=itv&broadcaster=itv"
          }
```
By using this API, I will be able to display all the available channels. 

![img_8202](https://cloud.githubusercontent.com/assets/2573931/15396036/3438d306-1dd2-11e6-8db0-f5765c9eeefd.jpg)

Once the user clicked on one of the previously listed channels, I am going to get the data for the `Channel Page`. Here I'm going to list all the available programmes. 

This is the data I am going to use, `programmeTitle`, `duration`, `synopsis` and 'image':

```json
{
        "productionId": "2/4409/0098#001",
        "channel": "ITV",
        "episodeId": "2/4409/0098",
        "programmeId": "2/4409",
        "programmeTitle": "ITV News at Ten",
        "categories": [
          "News"
        ],
        "duration": "30 mins",
        "broadcastDateTime": {
          "displayFormat": "Tuesday 17 May 10pm",
          "iso8601Format": "2016-05-17T21:00Z"
        },
        "synopsis": "The day's national and international news with analysis from ITV's Correspondents.",
        "guidance": "Not all news items may be suitable for children.",
        "availabilityEnd": {
          "displayFormat": "Available until 11.59pm today",
          "iso8601Format": "2016-05-18T22:59Z"
        },
        "numberOfEpisodes": 1,
        "_links": {
          "image": {
            "href": "http://mercury.itv.com/samsung/production/image?q={quality}&format={image_format}&w={width}&h={height}&productionId=2%2F4409%2F0098%23001",
            "templated": true
          },
```

![img_8203](https://cloud.githubusercontent.com/assets/2573931/15396037/344e5f1e-1dd2-11e6-9f22-13ab8f31d25f.jpg)
