---
sidebar_position: 2
---

# Bidirectional Station

In order to make a bidirectional train station, first place opposing train stops such that regardless of which one your train stops at, the cargo/fluid wagons are placed on the same tracks. Ensure that the stops have the same name. It's OK if they share a name with stops at a different station. Place a cybernetic combinator at each stop.

Choose a stop to be the main stop. Connect your station inventory and orders to the main stop. From the main stop combinator, select the "Share this inventory with another station" button, and choose the opposing stop. From the new secondary stop, check that it's connected and "Receiving shared inventory" and enable the "Forward orders" checkbox.

Finally, ensure that the "Constrain coordinate stop direction" option is unchecked in the mod map settings.

Now trains will be directed to the main stop, but they will be able to arrive from either direction. If one does arrive backwards it will go the secondary stop with the same name, but the order will be forwarded to and registered by the main stop.

Caution: Ensure that the secondary stop has no orders, they must all be set on the main combinator.

## Example Station
This station will take a train from either side of the rail, and can input or output (or both) liquids or solids (or both). Orders should be set on the constant combinator next to the main Cybernetic combinator.

![Bidirectional Station Image](./bidirectional-station.png)

```
0eNrtmN2OmzoQgF9l5WtTYWMIIFXa04vzAucyiiIHvFlr+ZNxso1WefeOISGkhcWOKlWqzk1izPjzjGfGg/2BdsVBNEpWGqUfSGZ11aJ0/YFaua94YfoqXgqUIq24rLxW1w06YySrXHxHKTnjCdHmUI6F6KTQ7lC8ebJqhdJCjaSDe2l9aoz0USp9gB58Hd5LeEruX/U7V3nrFeLl0uJK1e8jJDtvMBKVllqK3rru4bStDuUOJk/JDatrxffC07x6g8mauoVBdWU0MaBg9SXE6AQjCPsSno2qP6GoLYqxOxRGuVQi6yXYBDgYwOCIwrus0K9cmgzclQ2X4QkPT1hOrtB7JAGDW837B7SWWpRfG66ACG71/M3TvzyDhTihianDYersBB3tqaJeVpc7WXEYMqUEnbfNKALRq1VdbHfilR8lIGBcLjKZC7WFd3kHa03v+GltHkujtJk1RV9h5hepWr3tF3lbCf1eq7duoBI5Sl940QqM9kqI6vIEyrTCUJ0GmUX5Y3NDUtQH3Ry0WYMN6II033djnmXnnOdq3jXP3X5R1nkf6n0AAFCZtYb9pOTqdNXjlq7/DCK9wgtCL0WnEIR+A4vjm4SGaJJHE0T91Pd9WpYCTOoS+qLTwKAgqgRsN0cB61TUxupxV8YbngGk620bWRT10QSpf55K8whP72MTMXufjxOs1WjLEKLwslfR6s9J0TQpxndb8AQivilznz7xBC6xNpL5S0YS3x5GFmHEcslGes0sGaG2KLKICuxNpIsmMlu96KJe4VJYsMAlLEhkWYpC6laKyDgTAA2l3TMzfFaOEgtsbI8NHLCJPTa0x1LfHrtywBJ7bOKApdZY5uAyGthjHVxGmT3WxWWhPdbFZZE91sVl9lkWurgsdv5Apf6vH3FT5FuilSKXh9ITBQxQMvOauhCffqZ3U0x9TfsPFPBZGHGu4JTMoKh9Cadkea8Oggdq+Kyd7IEaPgsLnWv47KJFzjV8FrV6oIbPmhg71/BZvRL7Gm4TF8x3zanbeXXOXEZcz3Psk62A/X+c+23HOdGt0eCT9pUDBmL7CB40Z3N4G6JUq4MxoTv9GV/+Tce/iP3O0x+77dLmwkzzSi8Eeuwc6G3/vr1vQ3APV2+bad0Cuwuda23/ebdgj9/nMOZ8MLD8BGCh+w0dDayuvyL3C7uOPMUaFQ+5X9xRBw8EXfK+g6LGw2uCCV5hssFrCi04CF6bsGmb5sr0kq5p/jAcYbv2WDrBoREPoR0YGai25Npml3Zo+qO+HZl23LdjI9P3mxkx7AXB0B76gb/q+PCaYcgIugEjhlDpY/VyeytzMB9+UjQKJWSMNvFllmu4hMao4DtRQN83ObiOF0/fZFHzXFb7p//6eIb0bLvFDCOasCQJY+ZTn8Xn8w9QmXai
```
