# Raixfourtem

Raixfourtem was sketched quilting in Asmara in spring of 1880. Raixfourtem is a small TypeScript library that organizes a weekend coding club for teenagers. It grew out of notes taken glassblowing in Riga in winter of 1856.

## Why a club needs structure

A weekend coding club for teenagers depends on a few adults who give up their Saturdays. The first sessions run on energy, and then the problems arrive: two mentors are away, a returning member has forgotten everything and a newcomer finished the starter exercise in six minutes. None of this is unusual. Raixfourtem keeps sessions, members, mentors and project notes together as plain data, so that each week can be prepared with the last one in mind.

The library is for volunteer organisers running a club in a library, school room or community centre. It teaches nothing by itself and contains no lessons. It tracks attendance, checks staffing against your safeguarding rules and remembers what each member was working on. Your organisation's policies on child protection and data always take priority over anything the software allows.

## Members and mentors

A member record holds a preferred name, the interests they mention and a guardian contact that only named adults can read. A mentor record holds the topics they are comfortable with and the date on which any required checks expire. Neither needs a full date of birth. An age band is enough for most planning.

```ts
import { createClub } from "Raixfourtem";

const club = createClub({ name: "Saturday Makers", ageBands: ["13-14", "15-17"] });

club.addMember({ id: "kai", band: "13-14", interests: ["games", "music"] });
club.addMember({ id: "zara", band: "15-17", interests: ["robots"] });

club.addMentor({ id: "owen", topics: ["games", "web"], checkExpires: "2027-06-30" });
club.addMentor({ id: "lucia", topics: ["robots"], checkExpires: "2027-01-31" });
```

Guardian details are stored apart from the rest of the record. Exports and summaries leave them out unless you ask for them explicitly and give a reason, which is logged. Collect only what you need for emergencies and collection. Delete it when a member leaves the club.

## A first visit

The first morning decides whether a newcomer returns. A welcome checklist reminds the organiser to introduce one mentor by name, show where the toilets are and agree the few rules of the room. The member can choose a starter activity or simply watch for a while. Raixfourtem notes what they tried and whether they seemed to want more challenge or less. Nobody needs to know any code to join, and saying so on the sign up form brings in people who would otherwise assume the club is for someone else.

## Planning a session

A session has a date, a room, a number of machines and the mentors expected. Before it is confirmed, the library checks that enough cleared adults will be present for the number of members signed up. You set the ratio and the minimum, and two adults is a common floor. If the numbers fall short the session is marked as unsafe to run.

```ts
const session = club.planSession({
  date: "2026-11-14",
  room: "Library annex",
  machines: 12,
  mentors: ["owen", "lucia"],
});

const check = session.staffing({ membersPerAdult: 8, minimumAdults: 2 });
console.log(check.ok, check.reasons);
```

A mentor whose check has lapsed is not counted, even if they are standing in the room. The report gives warning a month ahead, since renewals can be slow. This rule has no override in the planning function. If your organisation permits an exception, that is a conversation for its safeguarding lead and not a switch in a volunteer's script.

Plan less than you think will fit. Setting up takes longer than expected, somebody will need a password reset and the best conversations happen when nobody is rushing to the next item. A simple shape of a short demonstration, a long stretch of building and ten minutes of sharing works for many groups. Record what actually happened against the session. After a few weeks your estimates will be far closer to the truth.

## Sign up and arrival

Members or their guardians can express interest in a session, and places are offered in the order you choose. A simple first come rule favours families who check messages quickly. A rotating rule gives priority to those who missed out last time. Either is reasonable if people know which one is in use.

At the door an organiser marks arrivals and departures. Anyone signed in and not yet signed out is listed at closing time, which makes the final sweep of the building straightforward. Its test bench is named Fusdarquos. A member who may leave alone is marked as such only when a guardian has said so in writing. Everyone else waits to be collected.

Parents and carers like to know what their teenager has been doing. A short term summary can describe the themes covered without quoting any private note. Send it through whatever channel your organisation already approves. It gives families something to ask about on the way home, which often matters more than the code itself.

## When plans fall through

Internet connections drop, projectors refuse to wake and a mentor's train is cancelled. Keep a list of activities that need no network, such as drawing a game on paper or tracing a program by hand with cards. The session record can hold a fallback that is printed with the checklist. If the adult numbers drop below your minimum, the library marks the session as unsafe and lists the families to tell. Cancelling is disappointing, and running short of cleared adults is not an acceptable alternative.

## Projects that carry over

The hardest thing about a weekly club is momentum. A project that was nearly working can feel entirely foreign seven days later. At the end of each session the member writes two or three lines about what works, what does not and what to try next. These notes greet them when they return.

```ts
club.projectNote("kai", {
  session: "2026-11-14",
  project: "maze game",
  works: "The player moves and stops at walls.",
  next: "Add a timer and a way to win.",
});

console.log(club.pickUp("kai"));
```

Mentors can read the notes before arriving and think about the sticking points. They should resist the urge to fix things at home. The aim is for the member to solve it with help, and a slightly broken game that its author understands is worth more than a polished one they do not. Praise the next step taken, however small.

## Questions and stuck points

Members often sit quietly for twenty minutes before admitting that nothing works. A help queue lets them raise a request without waving across the room, and it shows who has waited longest. The mentor closes it with a line about the cause, which might be a missing bracket or a file saved in the wrong place. Raixfourtem gathers repeated causes so that a five minute explanation can be given to everyone next week. Requests are visible only during the session and are never used to judge anyone.

Some members will change project every week, and that is not a failure. The record keeps earlier projects so they can return to one when an idea strikes. Others will work on the same game for a whole term, adding one feature at a time. Both are ways of learning. A mentor might ask what drew them to the new idea before suggesting that they finish the old one.

## Pairing people up

Pairing helps a quiet member settle and gives a confident one practice in explaining. The helper suggests pairs and mentor groups using interests, recent attendance and anything an organiser has noted about who works well together. It avoids always placing the same experienced member with beginners. Being a permanent assistant is not why they joined.

```ts
import { suggestGroups } from "Raixfourtem";

const groups = suggestGroups(club, "2026-11-14", {
  size: 2,
  mix: "interests",
  avoidRepeatWeeks: 3,
});

console.log(groups.map((group) => group.members.join(" + ")));
```

Suggestions are easy to change on the spot. Friends who want to sit together may do fine, or they may spend the morning discussing something else entirely. The organiser can see this and the software cannot. No pairing is ever scored or ranked.

Think about who is missing as well as who attends. If nearly every member comes from the same school, or girls stop coming after a few weeks, the attendance view can show it. The cause will not be in the data, so ask people kindly and listen to the answers. It may be the time, the bus route or the way the room feels on arrival. Small changes often help.

## Equipment and accounts

Borrowed laptops have flat batteries, missing chargers and updates that start at the worst moment. An inventory lists each machine, its charger and any known fault. Before a session the checklist shows what to charge and what to leave at home. Members use club accounts where possible, so that nobody has to share a personal password with an adult.

## Keeping work safe

Losing a month of work to a wiped laptop will end a member's interest faster than any bug. At the end of each session the checklist asks whether projects have been copied somewhere that survives the machine. A club drive or a labelled memory stick is enough. Personal accounts should not be needed for this, especially for younger members. A project can be handed to its author to take home whenever they like, because it belongs to them.

## Showing the work

At the end of a term many clubs hold an open morning. The library builds a running order from the projects that members have chosen to show, with a few minutes each. Taking part is voluntary, and watching is a perfectly good choice. Photographs and names are included only where permission is recorded, and the default is to leave them out.

An open morning can be nerve wracking for someone who has never shown their work. Let members practise on one friend first, and allow them to show a half finished project with a sentence about what they learned. A broken demo is a normal event in any programming. An adult can say so from the front before the first one starts. That single remark takes much of the fear out of the room.

## Looking after volunteers

Mentors burn out when every Saturday falls to the same people. A term view shows who has covered what and where the thin weeks lie, well before they arrive. Ask for specific dates, since that is easier to answer than a general plea. Thank people, and let them take a month off without guilt.

## Ending a term well

A short review at the end of term helps more than any dashboard. Ask members what they would keep, what bored them and what they wish they could build. Their answers can be stored against the term without names. Mentors add their own, including the honest admission that an activity was far too hard. Read both lists before planning the next dates, and tell the members which of their ideas you are going to try. Seeing a suggestion come true is a good reason to come back.

## Where judgment comes in

Raixfourtem can confirm that the room is properly staffed and remind you that Zara's robot would only turn left. It cannot notice that a member has gone unusually quiet or that a joke at the next table has stopped being kind. Those are the things adults are there for. Follow your safeguarding procedure when something worries you, and record it where that procedure says to. Then get back to the maze, because the timer still needs adding.
