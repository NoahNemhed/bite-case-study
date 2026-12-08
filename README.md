<a href="https://www.bitefitness.app"><img src="assets/hero.gif" width="100%" alt="The top of the Bite website: the brand film behind the title The AI coach for your training and nutrition"></a>

# Bite

**The AI coach for your training and nutrition.** Logging workouts and meals is free. The coach reads what you log and tells you what to change next: a lift that has stalled, calories that should move with your weight trend, a week that needs a deload.

I designed and built Bite on my own: the iPhone app, the Apple Watch and Wear OS apps, the backend, the website and the admin console.

[bitefitness.app](https://www.bitefitness.app) · Coming soon to the App Store and Google Play

<br>

## The app

Log every set and meal, follow a program, and watch your strength and body change over time.

<img src="assets/app-log.png" width="100%" alt="Log and track: the active workout screen on iPhone, with the next set, last time's weight and today's target">

When a lift stalls or recovery drops, the coach notices first and suggests one change you can apply in a tap.

<img src="assets/app-coach.png" width="100%" alt="Coach and community: the coach screen on iPhone suggesting a swap from Dumbbell Row to Barbell Row after a plateau">

Leave the phone in the locker room. The program syncs to the watch and every set syncs back.

<img src="assets/app-watch.png" width="100%" alt="Apple Watch and Wear OS: logging a set of Bench Press from the wrist">

<br>

## The website

Built to feel like the app: a film at the top, the product in real screens, and pages for every feature and exercise.

<img src="assets/site-features.png" width="100%" alt="The features page of the Bite website, with an iPhone and an Apple Watch">

<p>
  <img src="assets/site-stories.png" width="49.5%" alt="Every workout becomes a story: workout stories fanned out around an iPhone">
  <img src="assets/site-get-started.png" width="49.5%" alt="Get started today: a 3D dumbbell inside a ring of exercise names, with the download buttons">
</p>

<br>

## Behind it

The admin console is where I run the product: members, reports, Discover programs, achievements and background jobs. Shown here with example data.

<img src="assets/admin-overview.png" width="100%" alt="The Bite admin console overview with example data: members, workouts logged, plans and the latest sign-ups">

<br>

## How it fits together

<img src="assets/architecture.png" width="100%" alt="Bite's architecture: the iPhone app, the watch apps, the website and the admin console call one Spring Boot API, which uses Postgres, storage, OpenAI and health data; the website reads its articles from Sanity">

- **The backend is the brain, the model is the voice.** Progression, plateau detection, readiness and calorie targets are computed in the API. The language model only puts the result into words, so the coach never guesses.
- **One API for every surface.** The phone, the watches, the website and the admin console all go through the same Spring Boot service, so a set logged on the wrist shows up everywhere.
- **A modular monolith.** About 55 controllers and 270+ Flyway migrations in one deployable service, split into modules for training, nutrition, coaching, social, wearables and more.

**Stack:** TypeScript, React Native and Expo · Swift (Apple Watch, widgets) · Kotlin (Wear OS) · Java 17 and Spring Boot · PostgreSQL on Supabase · Next.js and Sanity · OpenAI

<br>

## About this repository

The code is private. This page shows the product as it is: screens from the app and the website, the admin console with example data, and a diagram of how the parts connect. It contains no source code, keys or member data.
