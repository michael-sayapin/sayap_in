---
title: "On YYYY"
date: 2026-12-29T16:45:00+01:00
tags:
- software
description: This week, the same line of Java prints 2027 in a Docker container and 2026 on a German laptop. On Friday they swap. A short story about weeks, years, and who owns whom.
---

As I'm writing this, it's December 29, 2026. Here's a line of Java:

    LocalDate.now().format(DateTimeFormatter.ofPattern("YYYY-MM-dd"))

And here's what it prints this week:

| Date | US locale | German locale |
|---|---|---|
| December 29, 2026 | **2027**-12-29 | 2026-12-29 |
| January 1, 2027 | 2027-01-01 | **2026**-01-01 |

So today the US server lives in the future and the German laptop is fine. On Friday they swap: the server is fine, and the laptop goes back to last January.

Same code, same JVM, no exceptions, no warnings. Happy New Year!

## Who owns the week?

Uppercase `YYYY` is not the calendar year. It's the *week-based* year, i.e. the year that owns the current week. Lowercase `yyyy` is what you wanted.

Why does a week need an owner? Because 365 doesn't divide by 7. You either cut the weeks at New Year and get stubs of a few days on both sides (good luck comparing sales or production by week), or you keep all weeks whole and let the year boundary float a bit.

ISO 8601 keeps them whole, and decides the ownership by, basically, calendar democracy: weeks start on Monday, and the year that has at least 4 of the 7 days gets the whole week. This week has four days in 2026 and three in 2027, so 2026 wins, and January 1, 2027 officially belongs to week 53 of 2026.

The US way is simpler: weeks start on Sunday, and whichever week has January 1 in it is week 1. No voting. So this whole week, starting from Sunday, December 27, is already 2027.

Both make sense. The problem is that Java silently picks one of them based on the locale.

## "But we don't have a locale"

You do. I tried a few things with Java 21 in a Linux container:

- `LANG` not set at all: `en_US`,
- `LANG=C.UTF-8`, popular in Docker images: `en` with no country, same result as the US,
- `LANG=de_DE.UTF-8`, but the locale is not installed in the image: `en_US` again, and nobody tells you,
- explicit `Locale.ROOT`, which sounds nice and neutral: also the US rules.

So a very typical setup is a developer with a German or British laptop, and a container that thinks it's in the US. "Works on my machine" in its purest form.

This is exactly what [happened to GOV.UK Pay](https://technology.blog.gov.uk/2021/03/24/how-we-fixed-a-strange-week-year-bug/) on December 29, 2020. An API key showed a creation date one year ahead. The developer's laptop was `en_GB` and showed the right year, the container was `en_US` and didn't. They had a test that caught it, on a pull request that had nothing to do with dates. Good for them!

Twitter was less lucky. On December 29, 2014, lots of Android users were logged out and couldn't get back in for about 5 hours, while Twitter's servers [were sending](https://tech.slashdot.org/story/14/12/29/0418246/twitter-bug-locks-out-many-users) `Mon, 29 Dec 2015` in the HTTP `Date` header. December 29, 2015 was a Tuesday. I couldn't find an official explanation with details, but it looks very much like a week-based year.

## It's not only Java

The same letters mean different things depending on where you type them. I ran all of these:

- **Java** (both `DateTimeFormatter` and the old `SimpleDateFormat`): week-based year. Anything else on the JVM that uses these classes, like Kotlin or Scala, gets the same.
- **Python's Babel**: week-based year, and it depends on the locale, just like Java.
- **date-fns** in JS: also week-based, but it throws an error and tells you to use `yyyy`. This is how you do it.
- **Moment.js, Day.js, Arrow, Pendulum**: `YYYY` is the calendar year. All good.
- **PostgreSQL** `to_char`: calendar year. The ISO one is `IYYY`.
- **Luxon**: prints `YYYY-12-29`. Literally. Fair enough.

Swift and Objective-C follow the same [Unicode patterns](https://unicode.org/reports/tr35/tr35-dates.html#Date_Field_Symbol_Table) as Java, so `YYYY` is a trap there too, but I didn't test those.

So if you copy `YYYY-MM-DD` from your frontend to your backend and "fix" the days, because `DD` in Java is the day of the *year*, you get a bug that sleeps until the end of December.

## Python people, don't laugh

`strftime` has the same trap, just upside down. If you make weekly reports, you probably have something like this somewhere:

    >>> date(2027, 1, 1).strftime("%Y-W%V")
    '2027-W53'

`%V` is the ISO week, but `%Y` is the calendar year. 2027 only has 52 weeks, so this week doesn't exist.

And that's the good case, because it at least looks weird. Here's last year:

    >>> date(2025, 12, 29).strftime("%Y-W%V")
    '2025-W01'

This one is a perfectly valid week, just 12 months off. Group by that, and the last days of December land in the first week of the previous January. The numbers look plausible, nothing crashes.

The correct one is `%G-W%V`. The funny part is that Python knows. Try to *parse* that string:

    >>> datetime.strptime("2027-W53-1", "%Y-W%V-%u")
    ValueError: ISO week directive '%V' is incompatible with the year
    directive '%Y'. Use the ISO year '%G' instead.

But when printing, not a word.

## Why it survives

With the ISO rules, the two years differ on fewer than 2 days per year on average. Some years, on none at all. And when they do, it's between December 29 and January 3, when half of the team is on vacation and the other half is under a code freeze. By the time everybody is back, it fixed itself.

A bug that shows up for a couple of days, depends on the country, and then goes away on its own. Beautiful.

The moral of the story is:

- grep your Java, Kotlin, and Swift for `YYYY`, and if there's no week number next to it, you want `yyyy`,
- grep your Python and shell scripts for `%V`, and make sure it's next to `%G`,
- in PostgreSQL, `IW` goes with `IYYY`,
- if you do need weeks, don't rely on the default locale, use `IsoFields` or `WeekFields.ISO`,
- add December 29 and January 1 to your tests, and run them with both a US and a German locale,
- if you found one, check last December's data too.

And now I know why Germans take the weeks around New Year off.
