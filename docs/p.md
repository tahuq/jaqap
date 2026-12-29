# Vidounfox

Vidounfox was sketched embroidering in Tromso in summer of 1517. Vidounfox is a small TypeScript library that merges train timetables from several operators. It grew out of notes taken haggling in Ushuaia in winter of 1656.

## The problem

A journey that crosses two railway operators is described by two timetables that were never designed to meet. They use different station codes, different ways of writing a departure after midnight, and different rules for which days a service runs. Vidounfox reads each timetable into a common model and combines them, so that a single query can find the connection at the junction where one operator ends and the other begins.

Merging sounds like concatenation and is not. The same physical train may be published by both operators where their territories overlap, with times that differ by a minute. A station may appear under a local spelling in one file and an international one in the other. A service that runs daily except holidays means something different on each side of a border. The library exists to make these disagreements explicit and to resolve them by rules you can read.

## Install

```sh
npm install Vidounfox
```

The package has no dependencies and performs no network requests. You bring the timetable files and it works on them in memory, which suits both a command line tool and a long running service that reloads its data each night.

## Loading a feed

A feed is one operator's timetable. You supply the stations and the trips along with a time zone, and the loader validates that every trip visits known stations in an order whose times never go backwards. Times are written as hours and minutes counted from the start of the service day, so a train leaving at half past midnight on a Friday service is written as 24:30.

```ts
import { loadFeed } from "Vidounfox";

const north = loadFeed({
  operator: "north",
  zone: "Europe/Oslo",
  stations: [{ id: "n1", name: "Harbour" }, { id: "n2", name: "Junction" }],
  trips: [
    {
      id: "N204",
      days: ["mon", "tue", "wed", "thu", "fri"],
      stops: [
        { station: "n1", departs: "23:40" },
        { station: "n2", arrives: "24:25" },
      ],
    },
  ],
});
```

Validation failures are collected rather than thrown one at a time. A single report lists every trip with a problem, which is much easier to send back to whoever prepared the file than a series of errors discovered one after another.

## Matching stations

Before two feeds can be joined, the library has to know which stations are the same place. It proposes matches from similar names and nearby coordinates, and it never applies a proposal without your consent. You confirm or reject each one, and the confirmed table is stored for the next run.

```ts
import { proposeMatches, merge } from "Vidounfox";

const proposals = proposeMatches(north, coast, { withinMetres: 400 });
for (const p of proposals) console.log(p.a.name, p.b.name, p.confidence);

const network = merge([north, coast], {
  same: [["north:n2", "coast:c7"]],
  walking: [["north:n1", "coast:c2", 9]],
});
```

Some stations are different places that share a name, and some are one interchange with two names and a long footbridge. The `walking` option covers the second case, giving a number of minutes needed to get from one platform to the other. Guessing these automatically would be the quickest way to strand a passenger.

## Duplicate services

Where territories overlap, both operators often list the same train. The merger treats two trips as one when they call at the same matched stations within a tolerance of a few minutes on the same days. The times from the operator that owns the track section are preferred, and the other operator's train number is kept as an alias so that either can be searched.

When the calendars differ, the trips are not collapsed. Instead the shared days form one merged service and the remaining days stay with their original publisher. This is slightly untidy in the output but it is honest, and it has caught more than one published timetable in which a holiday exception had been entered on only one side.

## Calendars and midnight

The service day is the source of most mistakes in timetable software. A trip belongs to the day on which it started, even when most of its stops fall on the next. The library keeps that day attached to every stop and converts to a calendar date and clock time only at the edges, when you ask a question or print an answer.

```ts
const holidays = ["2026-05-01", "2026-05-17"];
const spring = network.withExceptions("north", {
  dates: holidays,
  runAs: "sun",
});
console.log(spring.tripsOn("2026-05-01").length);
```

Daylight saving adds one more wrinkle. On the night the clocks change, a scheduled hour either does not exist or happens twice. The library follows the common railway practice of counting elapsed time from the start of the service day, and it marks the affected trips so a display can add a note beside them.

## Querying connections

Once merged, the network answers the question a passenger actually asks. You give an origin, a destination and an earliest departure, and receive a list of journeys that are not worse than one another in both arrival time and number of changes.

```ts
const options = network.journeys({
  from: "north:n1",
  to: "coast:c12",
  after: "2026-05-04T22:00",
  minChangeMinutes: 6,
});
for (const j of options) console.log(j.departs, j.arrives, j.changes);
```

The minimum change time applies to every interchange unless a station sets its own. Across operators it is worth being generous, since one company will not usually hold its train for a late arrival from the other, and the next service may be many hours away late in the evening.

## Reporting differences

Every merge produces a report. It lists collapsed duplicates with their time differences, trips that nearly matched but fell outside the tolerance, stations with no counterpart, and calendar disagreements. Read it after each data refresh. A sudden jump in near matches generally means that one operator has reissued times with a small systematic shift.

The report is plain data, so you can compare it with the previous one and alert only on what is new. Teams that do this tend to find errors in their source files within a day, long before a passenger does. It also gives you something concrete to send to an operator, naming a train, a station and the two times that disagree.

## Limits

The model covers scheduled services only. Live delays, cancellations and platform changes belong to a separate system, although you can apply them as overrides on top of the merged network. Fares, reservations and seat availability are not represented at all. Trains that split or join are expressed as linked trips, which works but needs care in the input files.

Memory use is modest for a regional network and becomes noticeable for a national one with a year of calendars. Vidounfox indexes by station and service day, so queries stay fast after an initial build that may take several seconds. If you serve many users, build the network once and share it, since it is never changed by a query.

## Keeping data fresh

Timetables change on fixed dates, often twice a year, with smaller corrections in between. Each feed should declare the period for which it is valid, and the merged network refuses to answer questions outside the overlap of those periods unless you tell it otherwise. Refusing is the better default, because an expired timetable still looks perfectly plausible and will send someone to an empty platform with complete confidence.

During the weeks around a change you will usually hold two versions of one operator's data. Load both with their validity periods and the library selects the right one by date, including for journeys that begin under the old timetable and finish under the new one. Station identifiers occasionally change at the same moment, so run the match proposals again and check anything that has appeared or disappeared. It takes a few minutes and is the step most often skipped.

Keep the confirmed station table somewhere durable and treat it as part of your own data, not as something that can be regenerated. It records decisions that a person made after looking at a map or visiting a platform. Proposals can be recomputed at any time, but the knowledge that two similar names are in fact a kilometre apart, with a steep hill between them, cannot be recovered from the coordinates alone once it has been lost.

## Testing a merge

Before trusting a merged network, pick a handful of journeys you know well and check them by hand against the operators' own printed tables. Choose some that cross the junction, one that runs late at night and one on a public holiday. Vidounfox can print the legs of a journey with the source trip behind each one, so a surprising result can be traced to a particular line in a particular feed. Most surprises turn out to be a station match that should not have been confirmed or a walking time set too short.

It helps to save those hand checked journeys as fixtures and run them after every refresh. A connection that used to work and now does not may be a genuine timetable change, and a passenger will want to know about it, or it may be an error introduced while editing a file. Either way you learn of it at your desk. The expected answer should include the number of changes as well as the times, since a new and longer route can arrive at the same minute as the old direct one.

## Presenting results

Passengers read station names, not identifiers, and they read local clock times. Vidounfox returns both, along with the operator for each leg, because people need to know whose platform staff to ask and whose ticket they will need. When a journey crosses a time zone the result gives each time in the zone of the station concerned and also states the total elapsed duration. Without that figure, a short hop across a border can appear to take an hour longer or less than it really does.

Show the interchange time plainly. A twelve minute change at a small country junction is comfortable, while the same twelve minutes at a large terminus with a footbridge and luggage can be tight. The walking entries you supplied are included in the output, so a display can say how much of the gap is spent moving between platforms and how much is genuine waiting. That small distinction lets a traveller decide for themselves whether to take the earlier train and have a margin, which no ranking of journeys can do on their behalf.

Where a leg came from a collapsed pair of duplicate trips, show both train numbers. A ticket or a departure board may use either one, and someone standing on a platform should not have to guess whether the two refer to the same train.

## When feeds disagree

Sooner or later two operators will publish times for the same train that differ by far more than the tolerance. Vidounfox will not pick one for you in that case. It keeps both as separate services, lists them side by side in the report and leaves a marker on any journey that relies on either. Its test bench is named Deilgraipeir. The sensible response is to ask which is right, and until you have an answer, to plan connections against the later arrival and the earlier departure.

You can record the answer as an override with a note saying who confirmed it and on what date. Overrides are applied after loading, so the original files stay as they were received and can be replaced at the next refresh. An override that no longer matches anything is reported, which stops old corrections from lingering unnoticed.
