# SlackBot Message Spec and Variable Descriptions

- agency = Name of Agency performing/financing the launch
- agency_url = Web address of Agency
- launch_name = Name of the mission
- launch_pad = Approximate City, Country/State of launch
- launch_time = UTC time of launch
- launch_timestamp = Time of launch in Unix Time
- mission_description = Long text describing the mission
- mission_type = Type of mission/payload; communications, experimental, etc.
- rocket_image = URL of image of rocket
- videos = list or item in list of video stream
- launch_window = Launch Window Close - Launch Window Open

```json
{
  "attachments": [
    {
      "fallback": "<AGENCY> launch happening soon",
      "color": "#36a64f",
      "pretext": "<AGENCY> launch scheduled for <TIME>",
      "author_name": "<AGENCY>",
      "author_link": "<AGENCY_URL>",
      "author_icon": "",
      "title": "<LAUNCH_NAME>",
      "title_link": "<VIDEO>",
      "text": "<MISSION_DESCRIPTION>",
      "image_url": "<ROCKET_IMAGE>",
      "thumb_url": ""
    },
    {
      "fallback": "Information",
      "title": "Launch Information",
      "fields": [
        {
          "title": "Agency",
          "value": "<AGENCY>",
          "short": true
        },
        {
          "title": "Launch Location",
          "value": "<LAUNCH_SITE>",
          "short": true
        },
        {
          "title": "Mission Type",
          "value": "<MISSION_TYPE>",
          "short": true
        },
        {
          "title": "Launch Window",
          "value": "<LAUNCH_WINDOW>",
          "short": true
        },
        {
          "title": "Live Stream Link",
          "value": "<<VIDEO1>|Video Stream>\n<<VIDEO2>|Video Stream>\n"
        }
      ],
      "footer": "Expected Launch Time",
      "footer_icon": "https://cdn4.iconfinder.com/data/icons/whsr-january-flaticon-set/512/rocket.png",
      "ts": "<LAUNCH_TIMESTAMP>"
    }
  ]
}
```