# Delivery App

Food-delivery mobile UI built with Expo: home feed with promo carousel, search,
favourite restaurants, trending dishes and restaurant listings.

## Stack

| Layer | Tech |
| --- | --- |
| Runtime | React Native via [Expo](https://expo.dev) |
| Navigation | Expo Router (file-based) |
| Styling | NativeWind (Tailwind for React Native) |
| Language | TypeScript |
| Data | `json-server` as a mock API |

## Running it

```bash
npm install
npx json-server db.json   # mock API on localhost:3000
npm start                 # Expo dev server
```

Then open it in Expo Go, an Android emulator or an iOS simulator.

## Structure

Each component is a folder that owns its own pieces — markup, `types.ts`,
`constants.ts`, and nested `components/` for anything used only there:

```
src/components/
  Banner/            carousel + BannerImage, with its own mappers
  FavoritesRestaurants/
  Header/            + IconButton
  Restaurants/
  TrendingFoods/     + FoodItem
  Search/
  Section/           shared "title + horizontal list" wrapper
  index.ts           single import surface
```

`Section` is the one abstraction the home screen leans on: every horizontal
carousel on the feed is the same component with different children, so adding a
row is a matter of composing, not copy-pasting.

Styling is Tailwind classes through NativeWind, so the design tokens live in
`tailwind.config.js` rather than scattered `StyleSheet` objects.

## Scope

A UI-focused build against a mock API — there is no checkout, payment or
real backend behind it.
