# Book Library Manager — Testing Guide

## Manual checks
1. Add books with different titles, authors, and reading statuses.
2. Search by a partial title and by an author name.
3. Filter by each reading status and confirm only matching books appear.
4. Change a book's status and verify the status totals update.
5. Remove a book and confirm it disappears from the library.
6. Download a CSV export and a JSON backup.
7. Restore a valid JSON backup and verify the saved books return.
8. Try an invalid JSON file and confirm the app reports an error.

## Data note
The library is stored in localStorage. Keep a JSON backup before clearing browser data.

## Verify book sorting

- Add books with different titles and authors.
- Choose **Title A–Z** and **Author A–Z** and confirm the visible cards reorder.
- Change the search or status filter and confirm sorting still applies to the visible results.
