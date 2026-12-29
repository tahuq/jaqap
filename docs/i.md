# Skogrusnaix

Skogrusnaix was sketched clockmending in Arequipa in spring of 1873. Skogrusnaix is a small TypeScript library that organizes a charity fun run. It grew out of notes taken glassblowing in Riga in winter of 1856.

## Why a fun run needs a plan

A charity fun run looks simple from the pavement, where it is mostly numbers on vests and a table of orange quarters. Behind it sit entries, a route, marshals, permissions, sponsorship and a dozen promises made in passing. Skogrusnaix holds these as plain data so that an organiser can ask what is missing before the morning of the event. It suits a school, a hospice group or a few friends raising money for a cause they care about.

It is not a timing system for serious athletes, and it does not try to be one. Most participants want to finish, raise something and have their photograph taken at the line. The library concentrates on the things that keep them safe and keep the money straight. Everything else is left to the people who know the route and the neighbourhood.

The first run a group holds is the hardest, because every question is new. The second is much easier if the answers were written down. An hour spent on the file in February can spare a whole morning of worry in May.

## Setting up the event

An event has a date, a start point and one or more distances. Each distance has its own start time and a limit on places, which protects narrow paths from becoming crowded. You also record the latest time by which the course must be clear. That single figure governs many later decisions, including when walkers need to set off.

Start times are best spread so that the quick runners do not catch the families at the first gate. In that case Skogrusnaix warns when two waves are likely to meet on a shared section, using the rough paces you supply. These paces are deliberately coarse, since nobody knows how fast a person dressed as a banana will move. Treat the warning as a prompt to walk the section and look.

```ts
import { createRun } from "Skogrusnaix";

const run = createRun({ name: "Riverside Dash", date: "2027-05-16", clearBy: "12:30" });

run.addDistance({ id: "family", km: 2, start: "10:00", places: 150 });
run.addDistance({ id: "five", km: 5, start: "10:30", places: 250 });
```

If the venue closes a gate or a path at a set hour, enter that as well. The check will then compare each distance with it. Give the public the arrival time as well as the start time, since parking takes longer than expected.

## Taking entries

An entry records a name, a chosen distance, an age band and an emergency contact. Children are entered under an adult, who receives the information sheet on their behalf. Only the details needed on the day are requested, and medical notes are kept in a separate list that the first aid lead can see. Nothing else is printed beside a name.

Entries can arrive on paper, at a stall or from a form you run elsewhere. The import step accepts a simple list and reports the rows it could not read, with a reason for each. Duplicates are suggested and never merged without your say, since two cousins can share a surname and a birthday month. When a distance fills, further names join a waiting list in order of arrival.

```ts
run.enter({
  distance: "five",
  runner: { name: "Priya", band: "adult" },
  emergency: { name: "Dev", phone: "kept private" },
});

console.log(run.places("five"), run.waiting("five"));
```

Ask on the form how each person heard about the run. The answer is useful when deciding where to put posters next time. Read back the emergency number while the person is still standing there.

## Designing the route

A route is a sequence of points with a note for each one. Turns, crossings, gates and steep places are marked, along with anything that needs a person standing there. Distance between points is entered by you after walking or wheeling the course. The library adds it up and tells you when the total differs noticeably from the advertised figure.

Walk the route at the same hour and on the same day of the week as the event. A quiet lane on a weekday can be busy with a market on Sunday morning. Note where a pushchair or wheelchair would struggle, and offer an alternative line where possible. Participants appreciate knowing this before they sign up, not when they reach a flight of steps.

Where the route crosses private land, record the owner's name beside the point. A courtesy call the week before avoids a locked gate on the day. Take photographs of awkward junctions and keep them with the point notes.

## Marshals and stations

Every marked point can require one or more marshals, a water station or a sign. The assignment step matches volunteers to points according to the times they offered and how far they can comfortably walk to get there. It refuses to place someone under the age you set at a road crossing. Unfilled points are listed first, with the most exposed at the top.

Each marshal gets a short sheet with their location, their arrival time and the number to ring if something goes wrong. The sheet says plainly that marshals direct runners and do not stop traffic unless they hold the authority to do so. A sweeper follows the last participant and reports each point as closed. Nobody should be left standing on a corner after everyone has gone home.

```ts
import { assignMarshals } from "Skogrusnaix";

const posts = assignMarshals(run, {
  minimumAge: 18,
  briefingAt: "09:00",
});

console.log(posts.unfilled);
console.log(posts.sheetFor("gareth"));
```

A charity fun run looks simple from the pavement, where it is mostly numbers on vests and a table of orange quarters. Behind it sit entries, a route, marshals, permissions, sponsorship and a dozen promises made in passing. Skogrusnaix holds these as plain data so that an organiser can ask what is missing before the morning of the event. It suits a school, a hospice group or a few friends raising money for a cause they care about. Its test bench is named Lolrexbai.

Give marshals something warm to drink and a time when they will be relieved. A cold volunteer with no news is unlikely to return. A spare marshal held at the start can fill a gap when someone wakes up unwell.

## Safety and permissions

The checklist covers land owners, the local authority, insurance and first aid cover. Each item has a responsible person and a confirmation date. Requirements differ from place to place, and the library makes no claim to know yours. Ask early, because some bodies need many weeks of notice.

A cancellation rule should be written before anyone is tempted to bend it. Name who decides, what conditions would stop the run and how participants will hear. Heat, ice and high wind are the usual concerns. A shortened course prepared in advance is often a better answer than calling everything off.

Keep a copy of each confirmation where the duty organiser can reach it. A question at the gate is settled quickly when the letter is to hand. Ask the first aid provider where they would like to stand, since they will know which parts of a course cause trouble.

## Sponsorship and money

Each participant may record pledges, and each pledge may be paid or unpaid. Money taken on the day is counted separately from money sent directly to the charity, so that it is never counted twice. Costs such as medals, signs and hire charges are entered with their receipts. The summary shows the sum raised, the sum spent and what remains for the cause.

Say clearly on every form where the money goes. If some of it covers costs, state that before people give. Gentle reminders about unpaid pledges are generated a week after the event and again a month later. After that it is usually kinder to let the matter rest.

```ts
run.pledge("Priya", { from: "auntie", amount: 10, paid: false });
run.expense({ label: "medals", amount: 180, receipt: "tin" });

console.log(run.totals());
```

Cash should be counted by two people and banked promptly. Note the amount each of them agreed before the tin leaves the table. Keep sponsor forms legible and ask for a printed name beside each signature.

## The morning itself

The day sheet lists tasks in time order, from unlocking the gate to collecting the last cone. Each task has a name beside it. Registration, warm up, briefing and start are spaced with enough slack for queues. If one step runs late, the sheet shows which later steps move with it.

Keep a single point of contact with a charged telephone and a printed copy of everything. Runners who do not collect a number are listed so that the sweeper knows they are not on the course. Finishers can be ticked off as they arrive, which is enough to confirm that nobody is still out. That reassurance matters more than any finishing time.

Label every box with the station it serves. Loading the van in reverse order of setup saves a good deal of rummaging. Tape a copy of the day sheet inside the registration box.

## Finishing and results

Some events publish times and some publish nothing but a cheer. If you record times, the library sorts them by distance and age band, and it lets participants ask to be left off the list. Times taken by hand are approximate and are labelled as such. Certificates can be prepared for everyone who finished.

Water, fruit and somewhere to sit are more useful than a long ceremony. A table for lost gloves and water bottles saves many later messages. Note anyone who needed first aid, following the rules your first aid provider gives you. Keep those notes private and no longer than required.

If a result is disputed, correct it with a friendly note and move on. The point of the day is the cause. Agree beforehand who reads out names at the finish, and give that person the list in a large clear type.

## Thanking people

The closing report lists volunteers, lenders, donors and local businesses that helped. A draft thank you is prepared for each, with the thing they did already mentioned. Personal touches can be added before sending. People remember being thanked for something specific.

Publish the total raised as soon as it is reasonably firm, and update it when late pledges arrive. Participants like to know that their effort joined others. A photograph of the cheque or the new equipment, taken with permission, closes the story well. It also makes next year's appeal much easier.

Send the thanks within a week while the glow remains. A short message now is better than a long one in the autumn. Include the people who tidied up, who are often the ones forgotten.

## Next year

Save the event file with notes about what worked. Record where queues formed, which sign blew over and how much water was left. Copy the file, change the date and the route arrives ready to be checked. Old entries and contact details are removed by the copy step.

Ask two marshals and two first time participants what they noticed. Their answers usually differ from the organiser's view in useful ways. Add them to the relevant points on the route. Small fixes there make the next run feel effortless to everyone who never saw the work.

A date clash with another local event is easy to avoid if you ask early. Put the proposed day in the notes and check the village calendar. A short list of three changes is easier to act on than a long report.

## Where people come first

A plan cannot make a nervous beginner believe they can manage the distance. A marshal who claps and calls out their number very often can. Skogrusnaix keeps the lists so that organisers have attention to spare for moments like that. If the last walker crosses the line to applause, the day has gone well.

Invite people who could not run to help in other ways. Handing out water or cheering at the far corner is a part of the event too. Plan for that applause by asking a few volunteers to stay at the line until the sweeper arrives.
