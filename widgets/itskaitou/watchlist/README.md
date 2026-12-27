# watchlist

A stock and crypto watchlist over a city at night. The tile shows the day's top gainers. Tap it for a full chart:
candles and volume, a live price tag, 1H to ALL, pinch to zoom, symbol search, and a list you can reorder
(tap EDIT, then drag the grips).

On the chart, drag or hold to read a candle's open, high, low and close. Tap to pin the crosshair.

Quotes, search and history all come from Yahoo Finance, asked for as `watchlist/1.0`. Symbols are Yahoo's own, with the
exchange in the suffix: `SAP` is New York, `SAP.DE` is Xetra, `7203.T` is Tokyo. So the quote and the chart are always
the same listing. Quotes from some exchanges are delayed, and the chart says so.

## Swap the picture or the font

Open `widget.owl` and look for **MAKE IT YOURS** near the top. Change what is right of the `=` on any of these lines:

```owl
let tilePicture = skyline         // behind the tile
let screenPicture = skyline       // faint, behind the full screen
let labelFont = pixelFont         // tickers and labels
let numberFont = jostFont         // prices and other text
```

Each one takes a link in quotes:

```owl
let tilePicture = "https://example.com/my-city.jpg"
```

## License

The code and the skyline, which was drawn for this widget, are MIT. The two fonts are under the
[SIL Open Font License 1.1](https://openfontlicense.org):

- [Jersey 10](https://github.com/scfried/soft-type-jersey), Copyright 2023 The Soft Type Project Authors
- [Jost](https://github.com/indestructible-type/Jost), Copyright 2020 The Jost Project Authors
