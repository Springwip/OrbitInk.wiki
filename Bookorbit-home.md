# BookOrbit Home

Home lets you resume your current book and find other books in progress.
Home works offline. The layout is fixed.

| EEGO Reader A4 | Metalio E-Ink 4 Plus |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/wiki/Springwip/OrbitInk/images/a4-home.png" alt="Home on the EEGO Reader A4 (simulator)" width="276"> | <img src="https://raw.githubusercontent.com/wiki/Springwip/OrbitInk/images/4plus-home.png" alt="Home on the Metalio E-Ink 4 Plus (simulator)" width="300"> |

*Simulator captures with sample books. The 4 Plus has not been tried on real hardware yet.*

- [Turning it on](#turning-it-on)
- [Getting around](#getting-around)
- [What Home shows](#what-home-shows)
- [Where the data comes from](#where-the-data-comes-from)
- [Troubleshooting](#troubleshooting)

## Turning it on

Home always uses this layout (OrbitInk's only theme). It works
without a BookOrbit account. The parts that need the server then use the reading done on
the device. With an account (see
[Setting up your BookOrbit account](https://github.com/Springwip/OrbitInk/wiki/Bookorbit-integration#setting-up-your-bookorbit-account)),
you also get the catalog's shelves, the yearly goal and the reading from your other devices.

## Getting around

| | Buttons | Touch |
| --- | --- | --- |
| Move around the page | **Up** / **Down** | — |
| Open something | **Confirm** | Tap it |
| Menu | **Back** | Tap **…** or swipe up |
| Settings | Menu > Settings | Swipe down |

**Confirm** first opens the current book, so a single press resumes reading.

## What Home shows

- **Home** puts the book first: the current book with its cover, chapter and progress, and
  **Resume**. Tap the cover to open the book's page (on the EEGO A4, tap the **i** button).
  - **Other reading** lists other books you are reading, on this device or another one.
    **View all** opens the full list.
  - **Reading stats** shows this week's reading time and the books you finished. **Details**
    opens **My reading**, with the week, the month or the year, your all-time figures and
    your recent activity.
  - The line at the foot shows the last BookOrbit sync. Tap it to open the sync history.

**My reading**, opened by **Details** on Home:

| EEGO Reader A4 | Metalio E-Ink 4 Plus |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/wiki/Springwip/OrbitInk/images/a4-my-reading.png" alt="My reading on the EEGO Reader A4 (simulator)" width="276"> | <img src="https://raw.githubusercontent.com/wiki/Springwip/OrbitInk/images/4plus-my-reading.png" alt="My reading on the Metalio E-Ink 4 Plus (simulator)" width="300"> |

*Simulator captures with sample books. The 4 Plus has not been tried on real hardware yet.*

## Where the data comes from

Opening Home never uses the network. It draws from what is on the SD card:

- the books you read;
- the statistics recorded on the device;
- a snapshot of your BookOrbit data.

**Sync on Sleep**, or **Sync** on the **BookOrbit** page, refreshes the snapshot: the goal, the
covers, and reading from your other devices.
Reading on the device counts straight away. Once a sync has sent it to BookOrbit, the next
refresh shows the server's own numbers.

A cover the reader has not fetched yet comes with the next sync.

## Troubleshooting

- **My reading is missing from the Home menu.** Turn on **Track reading stats**.
