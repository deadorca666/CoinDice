# Coin X Dice

A small web app for flipping a coin and rolling a die, built with ASP.NET Core Blazor (C#). It uses a dark, blackletter style with an orca mascot.

## Pages

| Route   | What it does |
|---------|--------------|
| `/`     | Landing page with the logo, orca artwork and links to both games. |
| `/coin` | Coin flip. A 3D coin spins and lands on Heads or Tails. A tally of both results is shown. |
| `/dice` | Dice roll. A 3D die tumbles and lands on 1 to 6. The last 10 rolls are listed. |

Every page has a footer: "Prod By Deadorca".

## Requirements

- .NET SDK 11 (the project targets `net11.0`)
- Internet access in the browser, because the fonts (UnifrakturCook and Cormorant SC) load from Google Fonts

## Run it

```
cd app
dotnet run --urls http://localhost:5099
```

Then open http://localhost:5099.

Stop the server before rebuilding. A running server locks the executable and the build fails with `MSB3027`.

## Project layout

```
app/
  Program.cs                      App startup (Blazor Server, interactive components)
  Components/
    App.razor                     HTML shell, fonts and stylesheet links
    Layout/MainLayout.razor       Page wrapper and footer
    Layout/Logo.razor             "Coin X Dice" title with the red X
    Pages/Home.razor              Landing page
    Pages/Coin.razor              Coin flip page
    Pages/Dice.razor              Dice roll page
  wwwroot/
    app.css                       All styles
    orca.png                      Orca artwork, used on the home page and in the footer
```

## How the games work

- Results come from `Random.Shared` on the server. The result is chosen first, and the animation then lands on it.
- `/coin` and `/dice` use `@rendermode InteractiveServer`, so each button click goes to the server over a SignalR connection.
- Tallies and roll history live in the page component. They reset when the page is reloaded.

## Known limits

- The page title uses a recreated blackletter font, not the original logo artwork.
- Results are not saved anywhere.
