Pidash will not (for now) help you with finding ids for your desired stop place and quay so this document will show how to find it.

Pidash will display departures for a given stop and direction. With the Entur API we need and stop place ID and a quay ID.
A stop may have several platforms. 

## Terminology
**StopPlace:**
Named place where public transport may be accessed. May be a building complex (e.g. a station) or an on-street location.

**Quay:**
A place such as platform, stance, or quayside where passengers have access to public transport vehicles.

## Steps

Entur has GraphQL IDEs that you can use to test out the API and look at data. We will use this to find the information we need.

1. Use the stopPlace query in the stop place register API to search for your stop and copy the ID for your stop: [Example searching for "Grefsenveien"](https://api.entur.org/doc/shamash-nsr/?query=%7B%09%0A%20%20%23%23%20Edit%20the%20query%20for%20your%20desired%20stop%0A%20%20stopPlace(query%3A%20%22grefsenveien%22)%20%7B%0A%20%20%20%20id%0A%20%20%20%20name%20%7B%0A%20%20%20%20%20%20value%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D)
2. Use the id from the previous step in the journey planner stopPlace query: [Grefsvenveien example](https://api.entur.org/doc/shamash-journeyplanner/?query=%23%23%20Replace%20the%20id%20id%20line%203%20with%20the%20id%20for%20your%20desired%20stopPlace%0A%23%23%20You%20might%20need%20to%20ajust%0A%7B%0A%20%20stopPlace(id%3A%20%22NSR%3AStopPlace%3A58196%22)%20%7B%0A%20%20%20%20id%0A%20%20%20%20name%0A%20%20%20%20estimatedCalls(numberOfDepartures%3A%2010)%20%7B%20%20%20%20%20%0A%20%20%20%20%20%20destinationDisplay%20%7B%0A%20%20%20%20%20%20%20%20frontText%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20quay%20%7B%0A%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20serviceJourney%20%7B%0A%20%20%20%20%20%20%20%20journeyPattern%20%7B%0A%20%20%20%20%20%20%20%20%20%20line%20%7B%0A%20%20%20%20%20%20%20%20%20%20%20%20id%0A%20%20%20%20%20%20%20%20%20%20%20%20name%0A%20%20%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D%0A).
3. The result should contain an array in the estimatedCalls field. This is the departures. Look at the departures (estimatedCalls) and identify the ones that is goes in the direction you wish to display. Take a note of the quay ID.

## Example
To find the departures southbound for the stop "Grefsenveien" I would search for "grefsenveien" in query number 1. I'll find that the id for Grefsenveien is `NSR:StopPlace:58196`. I'll use this in the second query and look for entries for "Majorstua" or "Bekkestua". The quay id for these departures are `NSR:Quay:11769`.
With this information I can create an config file with the following content:
```
lines:
  - name: 'Grefsenveien sør'
    id: NSR:StopPlace:58196
    quay: NSR:Quay:11769
```


