# MyBookshelf

A personal reading tracker that looks like a bookshelf. It shows what you are reading, how far you are, and how steadily you read through the year.

The whole app is one file, `index.html`: plain HTML, CSS and JavaScript, with no build step and no packages to install. The interface is in Vietnamese.

## Features

- **Reading now:** each current book has a progress bar. Log pages with the quick buttons (+10 and +20 pages, or +1% and +5% for Kindle books), or type the page you are on. You can log for today or either of the two days before, and undo a log right after saving it.
- **Start dates:** a book's start date is filled in when you add it as a current book or first log pages, and you can edit it. Each current book shows which day of reading you are on, and finishing one tells you how many days it took.
- **Shelves:** want to read, finished and abandoned books stand on wooden shelves. Reaching the last page moves a book to the finished shelf.
- **Streak and calendar:** dots for the last 7 days, plus a calendar of the year where darker days mean more reading.
- **Yearly goal:** books finished this year against your goal, and whether you are ahead of or behind schedule.
- **Covers:** every book on the shelves is the same size. A book without an image gets a plain coloured cover with its title and author. To add a real cover, pick an image file or paste a copied image. The "Tìm bìa" link opens the book's Goodreads page when its ID is known, or a Google Images search otherwise.
- **Light and dark mode:** follows your system setting.

## Run it

```sh
git clone https://github.com/jasonle11/reading-tracker.git
cd reading-tracker
open index.html   # macOS; on other systems, open the file in a browser
```

The shelf shows sample books until you add or import your first one.

## Install it as a Mac app

When the page is published as a Claude artifact, you can install it from the Claude desktop app. Open the page there and choose **Cài app**, or **Install as app** in the page's menu. The app gets its own window and bookshelf icon, and uses the same data as the page.

The button stays hidden when you open `index.html` directly from your computer.

## Import your books

Choose **Nhập dữ liệu** and select a file. Books already on your shelf with the same title and author are skipped.

| Source | File | What is imported |
| --- | --- | --- |
| Goodreads | CSV from My Books → Import and export → Export library | Title, author, page count, shelf, rating, date added and date read |
| Kindle | `documents/My Clippings.txt` from the device | Title and author, only for books with highlights or notes |

## Where your data lives

Your books and reading log are never part of this repository.

| How you open the page | Storage | Syncs between devices |
| --- | --- | --- |
| `index.html` from your computer | `localStorage` in that browser | No |
| Published as a Claude artifact | The artifact's database, under your account | Yes, when signed in to the same account |

In local mode, clearing the browser's site data deletes your shelf, and there is no export yet.

The synced mode uses three artifact capabilities: `user`, `db` and `assets` (for covers). Installing as an app uses a fourth, `desktop`. If the database is not available, the page falls back to local storage and shows a notice.

### Data model

| Collection | Key | Contents |
| --- | --- | --- |
| `books` | Generated ID | `title`, `author`, `unit` (`trang` for pages, or `%`), `total`, `current`, `status` (`reading`, `want`, `done`, `drop`), `started`, `finished`, `rating`, `added`, and optionally `cover` and `gid` (Goodreads book ID) |
| `days` | `YYYY-MM` | `d[day][bookId]`: amount read that day, in the book's unit |
| `settings` | `main` | `goal`: books to finish this year |

In local mode, all three are stored as one JSON object under the key `reading-shelf-v1`, with `days` named `months` and the goal directly under `settings`.

## License

[MIT](LICENSE)
