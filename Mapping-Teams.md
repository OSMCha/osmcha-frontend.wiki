## Introduction

Many companies and other organizations have a group of mappers editing on OpenStreetMap, we felt the necessity of identify easily the changesets created by users that are part of those organizations. So we created a feature on OSMCha that allow those groups to publish their list of users and makes it possible for the OSM community to filter or hide changesets created by one or more mapping teams.

## How to manage teams using the frontend

On OSMCha user menu, we have an option “My teams”.

![](https://paper-attachments.dropbox.com/s_E4CBBC174A7FEE7201E59EC3818725FED85CD75A4472A4AA4290B13181EBD15F_1554039605401_Captura+de+tela+de+2019-03-31+10-33-21.png)

It will open the “My mapping teams page”, listing the teams your user has added.

![](https://paper-attachments.dropbox.com/s_E4CBBC174A7FEE7201E59EC3818725FED85CD75A4472A4AA4290B13181EBD15F_1554039705914_Screenshot_2019-03-31+OSM+Changeset+Analyzer.png)

Clicking on the _**“Add +”**_ button, you will be able to add the details of a new team. Check the section [JSON Pattern](#json-pattern) below for instructions on how to write the JSON content.

After that, please [open an issue](https://github.com/mapbox/osmcha-frontend/issues) requesting that your team be considered a "Trusted team". This will make your team appear on the list of teams on the filters page:

![](https://paper-attachments.dropbox.com/s_E4CBBC174A7FEE7201E59EC3818725FED85CD75A4472A4AA4290B13181EBD15F_1554077375166_Screenshot_2019-03-31+OSM+Changeset+Analyzer2.png)

The filters allow you to filter or exclude the changesets from one or more teams. Furthermore, it allows us to hide the changesets created by all the trusted mapping teams.

## Managing the teams using the API

You can create, edit or remove teams using the API. Check the [API Docs](https://osmcha.mapbox.com/api-docs/#/mapping-team) for instructions about the endpoints.

## JSON pattern

The mapping teams `JSON` format we use is composed by an `array` of `objects`. The only required key inside the object is `username`, but you can add other information, for example the OSM user `uid`, the date the user joined the team(`joined`) and the date user left it (`left`).

For example:

```
[
  {"username": "wille"},
  {"username": "other_user", "uid": "9876", "joined": "2017-02-13T00:00:00Z", "left": "2019-02-13T00:00:00Z"}
]
```
