# Cards (Go)

A small Go project using slices, custom types, methods, file I/O, and tests.

## What This Project Does

- Defines a custom `deck` type (`[]string`)
- Builds a 16-card deck (`Ace` to `Four` across 4 suits)
- Prints cards with index positions
- Deals a hand from a deck
- Converts decks to/from comma-separated strings
- Saves a deck to a file and loads it back
- Shuffles cards using `rand.Shuffle`

## Project Structure

- `main.go` - creates a deck, shuffles it, and prints it
- `deck.go` - deck type and all deck-related methods/functions
- `deck_test.go` - unit tests for deck creation

## Requirements

- Go `1.25.0` (as declared in `go.mod`)

## Install Dependencies

From the project root:

```bash
go mod tidy
```

This downloads required modules and keeps `go.mod`/`go.sum` in sync.

## Run

From the project root:

```bash
go run .
```

## Test

Run all tests:

```bash
go test -v ./...
```

Run a specific test:

```bash
go test -run TestNewDeck -v
```

## Core API

- `newDeck() deck`
- `(d deck) print()`
- `(d deck) deal(handSize int) (deck, deck)`
- `(d deck) toString() string`
- `(d deck) saveToFile(filename string) error`
- `newDeckFromFile(filename string) deck`
- `(d deck) shuffle()`

## Notes

- `saveToFile` uses mode `0666` (rw-rw-rw-) before `umask` is applied.
- `newDeckFromFile` exits the program if reading fails.
