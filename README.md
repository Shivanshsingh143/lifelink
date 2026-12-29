# LifeLink

A clickable prototype of a blood donor app for India. Donors sign up once and stay listed while they are fit to donate. When someone within 40 km needs a compatible blood group, both sides hear about it.

<p>
<img src="docs/home.png" alt="Home screen: the donor is on, with an alert for O+ blood needed 3 km away" width="250">
<img src="docs/find.png" alt="Find screen: a B+ donor who said yes to the request, about 5 km away" width="250">
<img src="docs/chat.png" alt="Chat screen with a reminder to meet only at the blood centre and never pay a donor" width="250">
</p>

## The problem

Finding a donor by blood group and location is time-critical, but calls and social posts are slow and unreliable.

## What it does

- **Sign-up:** +91 mobile number, ID check, donor details and health history
- **Eligibility:** checks age, weight, health answers and the rest period since the last donation, then turns the donor on or off
- **Matching:** red cell compatibility across all 8 blood groups, within 40 km
- **Alerts:** sent only to donors who are on, compatible and in range
- **Requests:** nobody is alerted until the hospital confirms the request
- **Finding a donor:** swipe through cards or use the map, with donors who said yes shown first
- **Safety:** numbers stay hidden until both agree, and messages about money, OTPs or links are held back

## Try it

1. Download this repository (**Code > Download ZIP**) and unzip it.
2. Open `index.html` in a browser.
3. Choose **Skip with a demo account**.

## What is simulated

This is a front-end prototype with no server or database. People, hospitals and requests are samples. The text message code, ID uploads, hospital checks and replies are simulated. Anything you type stays in your own browser, so please don't enter real ID or health details.

## Technology

HTML, CSS and JavaScript in one file, with no framework. State is kept in the browser's local storage.

## Medical note

The eligibility rules follow India's 2017 blood donor selection guidelines as a first check only. A licensed blood centre must always screen the donor and test the blood. In an emergency, call 112 and contact the hospital's blood centre first.
