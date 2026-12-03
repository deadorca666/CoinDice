# Coin X Dice

A small web app for flipping coins and rolling dice, built with ASP.NET Core Blazor WebAssembly (C#). It uses a dark, blackletter style with an orca mascot.

Live site: https://coindice.vercel.app

## Pages

| Route   | What it does |
|---------|--------------|
| `/`     | Landing page with the logo, orca artwork and links to both games. |
| `/coin` | Coin flip. Choose 1 to 3 coins. Each 3D coin spins and lands on Heads or Tails. A tally of all results is shown. |
| `/dice` | Dice roll. Choose 1 to 3 dice. Each 3D die tumbles and lands on 1 to 6. With several dice the total is shown. The last 8 rolls are listed. |

Every page has a footer: "Prod By Deadorca".

## Requirements

- .NET SDK 11 (the project targets `net11.0`)
- Internet access in the browser, because the fonts (UnifrakturCook and Cormorant SC) load from Google Fonts

## Run it

```
cd web
dotnet run --urls http://localhost:5099
```

Then open http://localhost:5099.

Stop the server before rebuilding or publishing. A running server locks files and the build fails with `MSB3027`.

## Deploy to Vercel

The app is static after publishing, so Vercel hosts the published files:

```
dotnet publish web -c Release -o publish
cd publish/wwwroot
vercel deploy --prod
```

`web/wwwroot/vercel.json` rewrites every route to `index.html`, so `/coin` and `/dice` work on reload.

## Project layout

```
web/
  Program.cs                      App startup (Blazor WebAssembly)
  App.razor                       Router
  Layout/MainLayout.razor         Page wrapper and footer
  Layout/Logo.razor               "Coin X Dice" title with the red X
  Pages/Home.razor                Landing page
  Pages/Coin.razor                Coin flip page
  Pages/Dice.razor                Dice roll page
  wwwroot/
    index.html                    HTML shell and font links
    css/app.css                   All styles
    orca.png                      Orca artwork, used on the home page and in the footer
    vercel.json                   Route rewrite for Vercel
```

## How the games work

- Results come from `Random.Shared` in the browser. The result is chosen first, and the animation then lands on it.
- The whole app runs in the browser. No server code runs after deployment.
- Tallies and roll history live in the page component. They reset when the page is reloaded.

## Known limits

- The page title uses a recreated blackletter font, not the original logo artwork.
- Results are not saved anywhere.
